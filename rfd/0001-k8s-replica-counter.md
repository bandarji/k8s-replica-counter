---
authors: Sean Jain Ellis (sean.jain.ellis@gmail.com)
state: draft
---

# RFD 0001 - Kubernetes Replica Counter

## Required Approvers

Design (2): @evanfreed || @taraspos || @logand22 || @jimbishopp || @russjones

## What

Implement a Go server that interacts with a Kubernetes cluster, incorporating
automated builds, containerization, deployment, and testing.

## Why

This implementation accomplishes two goals.

1. The Go program demonstrates how Sean writes production code.
  - The code correctly addresses the assignment.
  - The code remains idiomatic to the language.
  - The code adheres to a coding style guide.
  - Functions have appropriate unit tests and instruction coverage.

2. The exercise gives Sean the opportunity to understand expected future work.

## Details

Server will deploy into a [kind][wwwkind] environment to reduce Kubernetes
node count to zero, where Docker containers represent nodes residing on a
laptop or other local system.

### API Structure

#### HTTP Endpoints

The service exposes the following unauthenticated HTTP endpoints. Failures
result in 5xx HTTP responses or an inability to establish TCP connectivity.
These return 200 HTTP responses when healthy.

- **`/info`**
  - **Dependencies**: None
  - **Responses**
    - `200`: JSON representing operating information (version, metrics, etc)
- **`/livez`**
  - **Dependencies**: None
  - **Responses**
    - `200`: Healthy pod
- **`/readyz`**
  - **Dependencies**: Kubernetes informer communicates with control plane
  - **Responses**
    - `200`: Pod ready to accept requests
    - `500`: Internal checks failed, kill and redeploy
    - `503`: Pod teardown underway, will remove from load balancer pool
- **`/startupz`**
  - **Dependencies**: None
  - **Responses**
    - `200`: Service completed initialization routines
    - `500`: Internal checks failed, kill and redeploy
    - `503`: Service waking, refer to deployment timeout for failed probing

#### Protocol Buffer Specification

The protobuf schema below remains compressed for space. The full API
specification will appear under the `/api` directory of this repository once
written for use by the client and server programs.

<!-- markdownlint-disable MD013 -->
```protobuf
service ReplicaCounter {
    rpc Ping(PingRequest) returns PingResponse;
    rpc GetDeployments(GetDeploymentsRequest) returns GetDeploymentsResponse;
    rpc GetReplicaCount(GetReplicaCountRequest) returns GetReplicaCountRequest;
    rpc SetReplicaCount(SetReplicaCountRequest) returns SetReplicaCountResponse;
}

message PingRequest {}
message PingResponse {}

message Deployment {
    string namespace = 1;
    string name = 2;
    uint32 replicas_wanted = 3;
    uint32 replicas_current = 4;
}

message GetDeploymentsRequest {
    string namespace = 1;
    string name = 2;
}

message GetDeploymentsResponse {
    repeated Deployment deployments = 1;
}

message GetReplicaCountRequest {
    string namespace = 1;
    string name = 2;
}

message GetReplicaCountResponse {
    uint32 replicas_current = 1;
}

message SetReplicaCountRequest {
    Deployment deployment = 1;
}

message SetReplicaCountResponse {
    uint32 replicas = 3;
}
```
<!-- markdownlint-enable MD013 -->

### Pod Lifecycle

Initialization will perform the following steps, at a minimum.

1. Read mTLS credentials.
1. Warm cache with read from Kubernetes informer.
1. Expose service endpoints and declare pod health status.

Teardown will perform the following steps, at a minimum, in response to
`SIGTERM` or `SIGINT` (graceful shutdown). Rolling upgrades performed by
Helm will also trigger this behavior.

1. Switch `/readyz` endpoint publish 503 HTTP responses.
1. Stop accepting new requests and complete in-flight requests (honor
processing timeouts).
1. Stop Kubernetes informer thread.
1. Return from `main()` to end service operations.

### Caching

Server caching will remain contained within the pod rather than refer to an
external service, or have clients connect to a caching layer. Caching will
not share data between server instances, instead each server's cache will
become eventually consistent following informer updates or cache updates
following TTL expirations.

### TLS Configuration

The client and server will encrypt communications using TLS v1.3, disabling
lower versions and legacy protocols. Mutual TLS will ensure privacy and
prevent impersonation between the client and server.

Automated certificate rotation remains outside the scope of this initial
implementation. Instead, `make install` will use OpenSSL tooling to
generate files necessary for encryption.

Go's TLS 1.3 implementation within `crypto/tls` does not support specifying
a cipher suite [link][cts]. Go's [offical blog post][obtcs] details the
decision for their TLS 1.3 implementation to negotiate encryption on a
[determined list][tdl] rather than leave that configurable by developers.

### Developer Workflows

#### Contributing

Refer to `CONTRIBUTING.md` regarding software updates.

#### Build and Deploy

**`make dependencies`**:

From the challenge documentation, the minimal requirements include Go, make
and Docker. This make command will verify additional required tools exist.

- Displays the list of required tools for this software's operations.
- Notifies the user when operations scripts cannot find a needed software
component.

**Dependencies**

This software requires the following installations on the deployment system.
Executing `make dependencies` notifies the user of dependencies not found.

**`make install`**:

- Generates a certificate authority locally.
- Uses local CA to sign client and service certificates.
- Configures kind with three nodes.
- Deploys server pods, according to Helm chart declarations.

**`make update VERSION=<0.1>`**:

- Writes a Helm chart to perform a rolling update.
- Update strategy will set `maxUnavailable: 0` to avoid API service
interruption.
- The `VERSION` make variable will stream edit the Go server file with the
version to return from the `/info` HTTP path (useful for monitoring upgrades).

**`make clean`**:

- Destroys the Kubernetes cluster.
- Removes the temporary certificate authority.

#### Tests

**`make test`**

- Performs unit tests on Go client and server.
- Reports code coverage for Go client and server instructions.

In addition to Go unit tests, a markdown file will describe client calls
useful for validating operations.

### Reconciliation

A `SetReplicaCount` call will have this server request act similar to
`kubectl scale deployment <name> --replicas=<value>`, where name matches
an existing deployed software and value refers to the desired count of
replicas. The server will not concern itself with task completion, it will
simply make the request. The client will write the updated replica count to
the server Helm chart to preserve the replica count for the next cluster build
or server deployment.

**Note**: `SetReplicaCount` requires `deployments/scale` `update` permission
to scale deployments within the Kubernetes cluster. Granting this permission
will come from constructing a `ServiceAccount` with the name of the server and
namespace, then applying rules to that name within an authorization role. The
implementation remains TBD, whether distinct YAML files sit alongside other
configuration for application at cluster build time, or the declaration
manifest will reside alongside the deployment, for Helm to manage.

Every `GetDeploymentsRequest` client call results in the writing of state
to a file readable by the server at build time. Upon a healthy server
deployment, the server will perform its own `SetReplicaCount` calls for
cluster pods. Any of these calls can fail, this marks an *attempt* to
preserve state, not a *guarantee*.

A `GetReplicaCount` immediately or shortly after a `SetReplicaCount` request
will provide data from the cache until TTL expiration or the Kubernetes
informer receives event updates to modify the cache. In other words, calls
to get replica counts after modifications via set requests might not reflect
changes made by `SetReplicaCount`.

Logging will record transactions within each server pod, passing information
to `stderr`. This implementation will consider logging ephemeral and provide
zero tooling to simulate transaction playback across server instances. A log
review can take place by using `kubectl logs <pod>`. While ephemeral,
Kubernetes might preserve logged output from previous pods, with the use of
the `-p` argument to kubectl.

### Conflicts

Synchronizing state across these servers remains a non-goal. In the same
manner that multiple `kubectl` executions can provide a cluster control plane
conflicting instructions, differing `SetReplicaCount` calls will result in
the most recent call resolving as the desired state.

## Trade-Offs and Non-Goals

The development window does not permit a robust implementation. The following
lists decisions, in no particular order, made to complete the challenge.

- TLS certificates get constructed at build time, without in-cluster
management.
- Get API calls do not consider pagination nor streaming.
- Client authentication relies solely on mTLS.
- Server leader elections do not take place; each processes client requests
independently.
- Server instances do not publish metrics for an observability stack.
- Server does not validate Kubernetes deployment scale. It issues requests
and reports effects, based on client calls.

<!-- markdownlint-disable MD013 -->
[wwwkind]: https://kind.sigs.k8s.io/
[cts]: https://github.com/golang/go/issues/29349
[obtcs]: https://go.dev/blog/tls-cipher-suites
[tdl]: https://cs.opensource.google/go/go/+/9d0819b27ca248f9949e7cf6bf7cb9fe7cf574e8:src/crypto/tls/cipher_suites.go;l=342-355
