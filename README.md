# java-spring-boot-patterns

Ten small Spring Boot 3.4 examples, each isolating one pattern (error format, threading model, data access, batch, modules, state machine, retry, native image, contract-first API) around a tiny Orders domain.

## What is inside

| Folder | What it shows | Run |
| --- | --- | --- |
| [`rest-problemdetail`](./rest-problemdetail) | RFC 9457 problem+json errors, including validation failures | `./mvnw -q test` |
| [`mvc-vs-webflux`](./mvc-vs-webflux) | Same blocking endpoint on MVC and WebFlux, timed with 100 concurrent requests | `./mvnw -q test \| grep RESULT` |
| [`virtual-threads`](./virtual-threads) | A blocking MVC endpoint with and without virtual threads, Tomcat capped at 10 threads | `./mvnw -q test \| grep RESULT` |
| [`data-jpa-jdbc-jooq`](./data-jpa-jdbc-jooq) | One query through JPA, JdbcClient and jOOQ on H2 | `./mvnw -q test` |
| [`batch`](./batch) | Spring Batch chunking, skip and restart after a simulated crash | `./mvnw -q test` |
| [`modulith`](./modulith) | Two Spring Modulith modules linked by an event, with a structure verification test | `./mvnw -q test` |
| [`statemachine`](./statemachine) | Order lifecycle as a Spring Statemachine with a guard (not runnable as committed, see its README) | `mvn -q test` |
| [`retry-and-session`](./retry-and-session) | Spring Retry with a fallback, and HTTP sessions stored in a database | `./mvnw -q test` |
| [`aot-native`](./aot-native) | Startup and memory script for JVM, Spring AOT and GraalVM native builds | `./measure.sh jvm` |
| [`openapi-first`](./openapi-first) | Controller interface and DTOs generated from an OpenAPI file | `./mvnw -q test` |

## Prerequisites

- Java 21 (the GraalVM `native-image` tool is only needed for the native part of `aot-native`).
- Network access to Maven Central on the first build. Each folder has its own Maven wrapper, except `statemachine`.
- No Docker and no external database: everything uses in-memory H2.
- Every folder uses the Spring Boot 3.4.5 parent, so versions stay consistent across examples.

## Status of each example

Not every folder is in the same state; check this before running one.

| Folder | State |
| --- | --- |
| `statemachine` | Does not build as committed: `pom.xml` declares `<parent>` twice and there is no Maven wrapper. Its README explains the one-block fix; the tests have never been run. |
| `aot-native` | The test and the AOT `package` step were run. `measure.sh` and the native build were not, so the repo has no startup or memory figures. `measure.sh` reads `/proc`, so it needs Linux. |
| Everything else | Runs with `./mvnw -q test`. |

## Results you can reproduce

Two folders print a `RESULT` line, measured on a 16-core WSL2 machine (your numbers will differ):

| Folder | Result | What it shows |
| --- | --- | --- |
| `mvc-vs-webflux` | MVC 342 ms, WebFlux blocking 1472 ms, WebFlux reactive 299 ms, WebFlux offloaded 311 ms | Blocking on a WebFlux event loop is about 4x slower than MVC; reactive code or `boundedElastic` removes the gap. |
| `virtual-threads` | 2062 ms on 10 platform threads, 263 ms with virtual threads | Same controller, same Tomcat limit; only `spring.threads.virtual.enabled=true` changes. |

## How to read it

Folders are independent; start with `rest-problemdetail` for the smallest one, then `mvc-vs-webflux` and `virtual-threads` for the two folders that print timings. Each folder README has the same sections: Goal, Run it, What it proves, Trade-offs and When not to use it.

Suggested paths:

- **Threading model:** `mvc-vs-webflux`, then `virtual-threads`.
- **API design:** `rest-problemdetail`, then `openapi-first`.
- **Structure and resilience:** `modulith`, `retry-and-session`, `batch`, `statemachine`.
- **Data access:** `data-jpa-jdbc-jooq`.
- **Startup and footprint:** `aot-native`.

## License

MIT, see [`LICENSE`](./LICENSE).
