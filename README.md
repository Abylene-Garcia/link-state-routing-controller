# Link-State Routing Controller

A centralized routing controller in Java, in the style of a software-defined networking (SDN) control plane. It holds the full network topology, and on every topology event (initial setup, link failure, link recovery, or cost change) it recomputes **every router's forwarding table** with Dijkstra's algorithm. It then publishes the new tables as one **atomic, versioned snapshot**. Clients talk to it over TCP with newline-delimited JSON.

Built for CSC 138 (Computer Networks) at Sacramento State, Fall 2026. The graded submission passed all 11 autograder tests, including link-failure rerouting, network partition, link recovery with a cost change, and invalid requests preserving state.

## What I built vs. what was provided

**I implemented** the two control-plane pieces in `cpe.java`:

| Component | What it does |
|---|---|
| `RoutingController.handle()` | Accepts `INIT` exactly once and rejects link changes before it. Applies the event to the topology, takes **one** graph snapshot, runs Dijkstra from every router against that same snapshot, builds all forwarding tables, and publishes them together as a single new generation. Returns an audit record with timestamps for each phase. |
| `ForwardingTableBuilder.build()` | Turns one router's shortest-path tree (distances plus predecessors) into a forwarding table. For each destination it walks the predecessor chain back to the source to find the **first hop**. It also marks the source itself and any **unreachable** routers explicitly. |

**Provided by the course:** the TCP server and JSON codec, the topology graph, the Dijkstra solver, the snapshot and store types, and input validation, all in the same single source file. The course also supplied the two test tools in this repo: `ForwardingTests.java` (unit tests for the table builder) and `TopologySimulator.py` (an end-to-end checker that compares every table against an independent Floyd-Warshall oracle).

## How it works

```text
 client ──JSON line──> cpe server
                          │
          INIT / LINK_DOWN / LINK_UP
                          v
              RoutingController.handle()   (synchronized: one event at a time)
                          │
         1. apply event to TopologyGraph   (invalid event -> ERROR, nothing changes)
         2. take ONE GraphSnapshot
         3. for each router: Dijkstra -> ForwardingTableBuilder
         4. publish ForwardingSnapshot(generation + 1, all tables)  <- atomic swap
                          │
          QUERY / SNAPSHOT read the current published snapshot
```

## Design decisions

- **Every table comes from one snapshot.** All routers' tables are computed from the same frozen copy of the graph. If tables were built from a graph that could change partway through, router A might route to B expecting B to forward onward, while B's table was built from a newer topology. That kind of mismatch causes routing loops and black holes.
- **Publish everything at once, or nothing.** The new tables are built in full first, then swapped in with a single `AtomicReference.set()`. A `QUERY` running at the same moment sees either the complete old generation or the complete new one, never a mix.
- **Rejected events leave no trace.** The topology is changed (and validated) before anything is published or the generation number moves. So an invalid event like a link to an unknown router returns `ERROR`, and the published tables and generation stay exactly as they were.
- **One event at a time.** `handle()` is `synchronized`, so events are processed strictly in order. A slow recomputation can never finish after a newer one and overwrite fresher tables with stale ones.
- **The first hop comes from predecessors.** Dijkstra gives each destination's *previous* router on the shortest path. A forwarding table needs the *next* router from the source, so the builder walks the predecessor chain backward until the step just before the source.

## Build and run

Requires **Java 21+**. It's one file with no dependencies and no build step:

```bash
java --source 21 cpe.java 8080
```

In another terminal, connect and type one JSON message per line:

```bash
nc 127.0.0.1 8080
```

## Testing

**Unit tests** for `ForwardingTableBuilder` (self route, multi-hop first hops, unreachable destinations, equal-cost ties, costs above the 32-bit range, immutability, and rebuilds that don't change earlier tables):

```bash
javac --release 21 -d build cpe.java ForwardingTests.java
java -cp build ForwardingTests
```
```text
PASS  self route
PASS  direct neighbor
PASS  multi-hop route
PASS  unreachable destination
PASS  complete table
PASS  selected equal-cost predecessor tree
PASS  large path cost
PASS  unmodifiable result
PASS  rebuild without obsolete routes
9/9 cases passed
```

**End-to-end simulator.** It drives a fresh controller through link failures, a partition, recoveries, a repeated link state, a cost change, seven kinds of invalid requests, and TCP messages that arrive split or combined. After every step it checks all 25 router-to-router routes against an independent Floyd-Warshall calculation:

```bash
java --source 21 cpe.java 8080          # terminal 1
python3 TopologySimulator.py --port 8080 # terminal 2
```
```text
PASS  initial tables (generation 1)
PASS  generation 2: R4-R5 down
PASS  generation 3: R2-R3 down
PASS  generation 4: R5-R4 up
PASS  generation 5: R2-R3 up
PASS  generation 6: R2-R3 up
PASS  generation 7: R4-R5 up
PASS  rejection preserves installed state
TCP baseline, failure, partition, recovery, rejection, and framing: PASS
```

## Sample session

A five-router topology. Each `>>` line is a request and each `<<` line is the controller's reply (timestamps trimmed).

```text
        1       1
   A ────── B ────── D ──2── E
    \               /
   4 \─── C ───────/ 1
```

```text
>> {"id":"q0","type":"QUERY","queries":[{"from":"A","to":"D"}]}
<< {"type":"ERROR","id":"q0","message":"Topology not initialized"}

>> {"id":"e1","type":"INIT","nodes":["A","B","C","D","E"],"links":[{"a":"A","b":"B","cost":1},{"a":"B","b":"D","cost":1},{"a":"A","b":"C","cost":4},{"a":"C","b":"D","cost":1},{"a":"D","b":"E","cost":2}]}
<< {"type":"ACK","id":"e1","eventType":"INIT","generation":1,...}

>> {"id":"q1","type":"QUERY","queries":[{"from":"A","to":"D"},{"from":"A","to":"E"}]}
<< {"type":"ROUTES","generation":1,"routes":[{"nextHop":"B","cost":2,"reachable":true,"from":"A","to":"D"},{"nextHop":"B","cost":4,"reachable":true,"from":"A","to":"E"}]}
```

**Link failure:** B–D goes down, and A reroutes through C.

```text
>> {"id":"e2","type":"LINK_DOWN","a":"B","b":"D"}
<< {"type":"ACK","id":"e2","eventType":"LINK_DOWN","generation":2,...}

>> {"id":"q2","type":"QUERY","queries":[{"from":"A","to":"D"},{"from":"A","to":"E"}]}
<< {"type":"ROUTES","generation":2,"routes":[{"nextHop":"C","cost":5,...,"to":"D"},{"nextHop":"C","cost":7,...,"to":"E"}]}
```

**Partition:** D–E goes down, so E is cut off.

```text
>> {"id":"e3","type":"LINK_DOWN","a":"D","b":"E"}
<< {"type":"ACK","id":"e3","eventType":"LINK_DOWN","generation":3,...}

>> {"id":"q3","type":"QUERY","queries":[{"from":"A","to":"E"}]}
<< {"type":"ROUTES","generation":3,"routes":[{"nextHop":null,"cost":null,"reachable":false,"from":"A","to":"E"}]}
```

**Invalid event:** the controller rejects it, and the generation stays at 3.

```text
>> {"id":"e4","type":"LINK_UP","a":"X","b":"E","cost":3}
<< {"type":"ERROR","id":"e4","message":"Require distinct known link endpoints"}

>> {"id":"q4","type":"QUERY","queries":[{"from":"A","to":"E"}]}
<< {"type":"ROUTES","generation":3,"routes":[{"nextHop":null,"cost":null,"reachable":false,...}]}
```

**Recovery with a new cost:** D–E comes back at cost 5.

```text
>> {"id":"e5","type":"LINK_UP","a":"D","b":"E","cost":5}
<< {"type":"ACK","id":"e5","eventType":"LINK_UP","generation":4,...}

>> {"id":"q5","type":"QUERY","queries":[{"from":"A","to":"E"}]}
<< {"type":"ROUTES","generation":4,"routes":[{"nextHop":"C","cost":10,"reachable":true,"from":"A","to":"E"}]}
```

Each `ACK` also reports how long that event took from acceptance to publication. In this run it was about 0.5 ms per link change on five routers, and the first `INIT` took about 6.7 ms while the JVM warmed up.

## Limitations and what I'd improve next

- **Full recomputation on every event.** Each change reruns Dijkstra from all *N* routers. That's fine for the assignment's 64-router limit, but a larger network would want incremental shortest-path updates that recompute only the trees affected by the changed link.
- **Repeated predecessor-chain walks.** The builder walks each destination's chain back to the source separately, which repeats work along shared path prefixes. Caching each node's first hop as it's discovered would make table building linear in the number of routers.
- **Tests cover the builder and the wire protocol, not concurrency.** The simulator uses one connection. Next I would add a test that hammers `QUERY` from many connections during a burst of link changes, to show that no reader ever sees a mixed generation.
