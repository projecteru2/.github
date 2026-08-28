# Eru

A stateless, engine-agnostic resource scheduler. Eru core allocates CPU, memory, GPU and storage across pods of nodes and deploys workloads on Docker containers or virtual machines through a single gRPC API; agents on each node report health and workload status back.

**Documentation: [projecteru2.github.io](https://projecteru2.github.io/)**

### Data plane

| Repository | Description | Docs |
|---|---|---|
| [mithril](https://github.com/projecteru2/mithril) | Fast thread-per-core Redis Cluster proxy in Rust — RESP2/RESP3, transparent topology absorption, per-slot multi-key fan-out, cluster emulation | [docs](https://projecteru2.github.io/mithril/) |

### Core

| Repository | Description | Docs |
|---|---|---|
| [core](https://github.com/projecteru2/core) | The scheduler — gRPC API, resource allocation strategies, Docker / VM engines, etcd or redis metadata, pluggable resource plugins | [docs](https://projecteru2.github.io/core/) |
| [agent](https://github.com/projecteru2/agent) | Per-node agent — workload health checks, log forwarding, node status heartbeat and Prometheus metrics for Docker and yavirt runtimes | [docs](https://projecteru2.github.io/agent/) |
| [cli](https://github.com/projecteru2/cli) | Command-line client — pods, nodes, workloads, images, networks and lambdas over the core gRPC API | [docs](https://projecteru2.github.io/cli/) |
| [resource-extend](https://github.com/projecteru2/resource-extend) | Out-of-tree resource plugins — GPU and storage/volume scheduling as external plugin binaries | [docs](https://projecteru2.github.io/resource-extend/) |

### Tooling

| Repository | Description | Docs |
|---|---|---|
| [quickstart](https://github.com/projecteru2/quickstart) | Start a standalone Eru and run something on it | [docs](https://projecteru2.github.io/quickstart/) |
| [footstone](https://github.com/projecteru2/footstone) | Container images for building and testing the Eru system | [docs](https://projecteru2.github.io/footstone/) |
