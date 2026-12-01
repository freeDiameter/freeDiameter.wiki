# Testbed Videos

These historical demonstrations show freeDiameter in two testbeds: a direct two-peer exchange and a multi-relay failover setup. The diagrams below reconstruct the topologies described on the legacy site.

## Simple testbed

Two Diameter peers connect directly and use `test_app` to exchange a test message.

```mermaid
flowchart LR
    CLI["Client: cli.simple.testbed.aaa"] <-->|"Diameter connection / test_app"| SERV["Server: serv.simple.testbed.aaa"]
```

[Watch: **[demo] I - test_app simple testbed**](https://www.youtube.com/watch?v=FQwPBncbIxQ) (4:03)

- 0:00–0:38 — Prepare the build with CMake.
- 0:39–2:15 — Compile freeDiameter.
- 2:24–3:00 — Start both daemons and check the connection logs.
- 3:00–3:50 — Trigger a `test_app` ping and inspect the logs.
- 3:51–4:03 — Stop the daemons.

## Failover testbed

The four peers span realms `a` and `b`. The primary route is through `proxy.b` (blue); the alternate route is through `proxy.a` (green). The gray line is the inter-relay peer connection. Client and server do not connect directly.

```mermaid
flowchart LR
    subgraph Realm_a["Realm a"]
        NAS["Client: nas.a.rt.testbed.aaa"]
        PA["Relay: proxy.a.rt.testbed.aaa"]
    end
    subgraph Realm_b["Realm b"]
        PB["Relay: proxy.b.rt.testbed.aaa"]
        SERV["Server: serv.b.rt.testbed.aaa"]
    end
    NAS -->|"Primary route"| PB
    PB --> SERV
    NAS --> PA
    PA --> SERV
    PA <-->|"Inter-relay peer connection"| PB
    linkStyle 0,1 stroke:#0969da,stroke-width:3px
    linkStyle 2,3 stroke:#1a7f37,stroke-width:3px
    linkStyle 4 stroke:#8c959f,stroke-dasharray:5 5
```

### Preparation

[Watch: **[demo] II - failover - A: preparation**](https://www.youtube.com/watch?v=sTlunjatL_w) (4:35)

- 0:00–0:19 — Explain the topology.
- 0:20–1:19 — Start the relays and check their connection.
- 1:20–2:44 — Add the server and client; each connects to both relays.
- 2:45–3:27 — Check the monitoring output and trigger `test_app`.
- 3:28–4:35 — Confirm the test exchange.

### Failover demonstration

[Watch: **[demo] II - failover - B: demonstration**](https://www.youtube.com/watch?v=9YyZpB8JHyA) (6:56)

- 0:08–1:53 — Stop `proxy.b` to demonstrate notified failover, restart it to observe failback, then stop `proxy.a`.
- 1:55–5:45 — Cut and restore `proxy.b`'s network links to demonstrate detected failover, reconnection, and failback.
- 5:45–6:56 — Stop the server and relay and inspect the resulting error.

## Historical notes

These recordings and their companion configurations are old; use them to understand the demonstrations, not as current build or deployment instructions. For maintained instructions, see the [current documentation](https://github.com/freeDiameter/freeDiameter/tree/master/doc) and the [build quickstart](https://github.com/freeDiameter/freeDiameter#building-and-testing). The reconstructed diagrams follow the legacy [Simple Testbed](https://www.freediameter.net/trac/wiki/TBSimple.html) and [Failover Testbed](https://www.freediameter.net/trac/wiki/TBFailOver.html) descriptions.