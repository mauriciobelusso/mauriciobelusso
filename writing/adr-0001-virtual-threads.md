# ADR 0001: Virtual Threads for I/O-bound Java services

- **Status:** Accepted
- **Scope:** JVM microservices on Kubernetes, blocking I/O

## Context

The services ran on Java 17 with platform threads. Most of a request is time spent waiting on the network or the database, and each waiting request held a platform thread.

## Decision

Move the services from Java 17 to Java 25 LTS and run the blocking work on virtual threads. Keep the blocking style.

The version matters for `synchronized`. On Java 21, a virtual thread that blocks inside `synchronized` pins its carrier. JEP 491, delivered in JDK 24, removes that, so existing `synchronized` blocks did not have to be replaced with `ReentrantLock`.

## Alternatives

1. **Stay on platform threads.** No change to make, and the cost of one platform thread per blocking call stays.
2. **Spring WebFlux.** Fits the concurrency model, but asks for a rewrite of the blocking code in the call path.
3. **Bigger pods, more replicas.** Hides the wait and raises the bill.

## Consequences

- Average CPU went from 100 to 30 mcores.
- Memory went from 1.3 GB to 900 MB.
- Both were measured in the same environment. The JVM version and the threading model changed together, so the gain belongs to the pair and not to virtual threads alone.
- Native calls can still pin the carrier. The `jdk.VirtualThreadPinned` JFR event shows where.

Portuguese version: [O carrier preso no synchronized](https://blog.mauriciobelusso.dev/o-carrier-preso-no-synchronized/)
