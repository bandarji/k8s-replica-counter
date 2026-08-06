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
1. The exercise gives Sean the opportunity to understand expected future work.

## Details

### API Structure

#### HTTP Endpoints

The service exposes the following unauthenticated HTTP endpoints. Failures
result in 5xx HTTP responses or an inability to establish TCP connectivity.
These return 200 HTTP responses when healthy.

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

Compressed for space, refer to `/path/to/*.proto` for full content and
comments.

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

message GetReplicaCountRequest {
    uint32 replicas = 3;
    uint32 cache_ttl = 4;
}

message SetReplicaCountRequest {
    string namespace = 1;
    string name = 2;
    uint32 replicas = 3;
}

message SetReplicaCountResponse {
    uint32 replicas = 3;
}
```

### Pod Lifecycle

Initialization will perform the following steps, at a minimum.

1. Read mTLS credentials.
1. Warm cache with read from Kubernetes informer.
1. Expose service endpoints and declare pod health status.

Teardown will perform the following steps, at a minimum.

1. Switch `/readyz` endpoint publish 503 HTTP responses.
2. Complete in-flight requests.
3. Stop Kubernetes informer thread.
4. Return from `main()` to end service operations.

### Caching

### TLS Configuration

### Developer Workflow

SJE:
Ease of contributing to the project from a fresh clone
Ease of building, running and testing the server

### Reconciliation

### Conflicts

### Automation

[wwwkind]: https://kind.sigs.k8s.io/
