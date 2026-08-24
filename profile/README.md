# Eru

A stateless, engine-agnostic resource scheduler. Eru core allocates CPU, memory, GPU and storage across pods of nodes and deploys workloads on Docker containers or virtual machines through a single gRPC API; agents on each node report health and workload status back.

**Documentation: [projecteru2.github.io](https://projecteru2.github.io/)**

### Core

| Repository | Description | Docs |
|---|---|---|
| [core](https://github.com/projecteru2/core) | The scheduler — gRPC API, resource allocation strategies, Docker / VM engines, etcd or redis metadata, pluggable resource plugins | [docs](https://projecteru2.github.io/core/) |
| [agent](https://github.com/projecteru2/agent) | Per-node agent — workload health checks, log forwarding, node status heartbeat and Prometheus metrics for Docker and yavirt runtimes | [docs](https://projecteru2.github.io/agent/) |
| [cli](https://github.com/projecteru2/cli) | Command-line client — pods, nodes, workloads, images, networks and lambdas over the core gRPC API | [docs](https://projecteru2.github.io/cli/) |
| [resource-extend](https://github.com/projecteru2/resource-extend) | Out-of-tree resource plugins — GPU and storage/volume scheduling as external plugin binaries | [docs](https://projecteru2.github.io/resource-extend/) |

### Virtualization

| Repository | Description | Docs |
|---|---|---|
| [yavirt](https://github.com/projecteru2/yavirt) | Yet another virt daemon — libvirt-backed VM runtime driven by core | — |
| [libyavirt](https://github.com/projecteru2/libyavirt) | Go client library for yavirt | — |
| [vmihub](https://github.com/projecteru2/vmihub) | Image hub for virtual machine images | — |

### Tooling

| Repository | Description | Docs |
|---|---|---|
| [footstone](https://github.com/projecteru2/footstone) | Dockerfiles for building and testing the Eru system | — |
| [quickstart](https://github.com/projecteru2/quickstart) | Start a standalone Eru and run something on it | — |
| [docker-cni](https://github.com/projecteru2/docker-cni) | CNI wiring for Docker workloads | — |
| [grpctest](https://github.com/projecteru2/grpctest) | A utility to test gRPC services | — |
| [white-paper](https://github.com/projecteru2/white-paper) | Design white paper of Eru | — |
