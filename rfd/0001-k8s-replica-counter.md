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

Server will deploy into a [kind][wwwkind], a Kubernetes cluster with Docker
container nodes.

### API Structure

### Server Interaction With Kubernetes Control Plane

The server will use the [`client-go`][client-go] library to interact with the
Kubernetes control plane. Rather than poll the Kubernets API, the library
contains handlers for events, through what the community calls informers.
An informer maintained an eventually-consistent resource view. When the
server starts the informer, it lists deployments then watches for updates
as events occur. The server will not require API requests to the control
plane in reaction to deployment changes.

### Caching

Server caching will remain contained within the pod rather than refer to an
external service, or have clients connect to a caching layer. Caching will
not share data between server instances, instead each server's cache will
become eventually consistent following informer updates or cache updates
following TTL expirations.

#### HTTP Endpoints

The service exposes the following unauthenticated HTTP endpoints. Failures
result in 5xx HTTP responses or an inability to establish TCP connectivity.
These return 200 HTTP responses when healthy.

<!-- markdownlint-disable MD013 -->
- **`/info`**
  - **Dependencies**: None
  - **Responses**
    - `200`: JSON representing operating information (version, metrics, etc)
- **`/livez`**
  - **Dependencies**: None
  - **Responses**
    - `200`: Healthy pod
- **`/readyz`**
  - **Dependencies**: Kubernetes informer establishes communications with the Kubernetes control plane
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
<!-- markdownlint-enable MD013 -->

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

To contribute, create a new branch for your pull request. Adhere to the
challenge-approved [style guide][style] for Go programming.

#### Build and Deploy

**`make dependencies`**:

From the challenge documentation, the minimal requirements include Go, make
and Docker. This make command will verify additional required tools exist.

1. Displays the list of required tools for this software's operations.
1. Notifies the user when operations scripts cannot find a needed software
component.

**Dependencies**

This software requires the following installations on the deployment system.
Executing `make dependencies` notifies the user of dependencies not found.

**`make install`**:

1. Verifies the required build and deployment tooling on the system running
`make`.
1. Generates a local certificate authority and mTLS certificates.
1. Builds the client and server binaries from the Go source code.
1. Creates a three-node kind cluster.
1. Deploys the server pods, in accordance with Helm chart declarations.
1. Waits for Kubernetes to report server pod readiness. This step validates
the server deployment by way of HTTP health endpoints.

**`make update`**:

1. Writes a Helm chart to perform a rolling update. Sets `maxUnavailable: 0`
to avoid API service interruption.
1. The version should always increment, using `date +%s` in place of semver or
other convention. The `/info` HTTP path returns this version number, baked
into the pod at compile time.

**Deployment Details**

Helm will manage server deployment. A single YAML can suffice for new
deployments and rolling upgrades, comprised of `ServiceAccount`, `Role`, 
`RoleBinding`, `Secret`, `Service` and `Deployment` sections. These sections
will fan out to separate files with Helm variables, for better manageability.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: replica-counter
  namespace: default
  labels:
    app: replica-counter
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: replica-counter
  namespace: default
  labels:
    app: replica-counter
  rules:
    - apiGroups:
        - apps
      resources:
        - deployments
      verbs:
        - get
        - list
        - watch
    - apiGroups:
        - apps
      resources:
        deployments/scale
      verbs:
        - get
        - update
        - patch
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: replica-counter
  namespace: defult
  labels:
    app: replica-counter
subjects:
  - kind: ServiceAccount
    name: replica-counter
    namespace: default
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: replica-counter
---
apiVersion: v1
kind: Secret
metadata:
  name: replica-counter-tls
  namespace: default
  labels:
    app: replica-counter
type: Opaque
data:
  # These update with "make install" (base64 encoded strings)
  ca.crt: ""
  tls.crt: ""
  tls.key: ""
---
apiVersion: v1
kind: Service
metadata:
  name: replica-counter
  namespace: default
  labels:
    app: replica-counter
spec:
  type: ClusterIP
  selector:
    app: replica-counter
  ports:
    - name: grpc
      protocol: TCP
      port: 50051
      targetPort: grpc
    - name: health
      protocol: TCP
      port: 8080
      targetPort: health
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: replica-counter
  namespace: default
  labels:
    app: replica-counter
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      app: replica-counter
  template:
    metadata:
      labels:
        app: replica-counter
    spec:
      serviceAccountName: replica-counter
      terminationGracePeriodSeconds: 30
      containers:
        - name: replica-counter
          # Have not quite figured out the versioning yet
          image: replica-counter:<latest version>
          imagePullPolicy: IfNotPresent
          ports:
            - name: grpc
              containerPort: 50051
              protocol: TCP
            - name: health
              containerPort: 8080
              protocol: TCP
          env:
            - name: TLS_CA_FILE
              value: /etc/replica-counter/tls/ca.crt
            - name: TLS_CERT_FILE
              value: /etc/replica-counter/tls/tls.crt
            - name: TLS_KEY_FILE
              value: /etc/replica-counter/tls/tls.key
          volumeMounts:
            - name: tls
              mountPath: /etc/replica-counter/tls
              readOnly: true
          startupProbe:
            httpGet:
              path: /startupz
              port: health
            initialDelaySeconds: 1
            periodSeconds: 2
            timeoutSeconds: 1
            failureThreshold: 30
          readinessProbe:
            httpGet:
              path: /readyz
              port: health
            periodSeconds: 5
            timeoutSeconds: 1
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /livez
              port: health
            periodSeconds: 10
            timeoutSeconds: 1
            failureThreshold: 3
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
      volumes:
        - name: tls
          secret:
            secretName: replica-counter-tls
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: replica-counter
  namespace: default
  labels:
    app: replica-counter
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: replica-counter
```

**`make clean`**:

1. Destroys the Kubernetes cluster.
1. Removes the temporary certificate authority.

#### Tests

**`make test`**

1. Performs unit tests on Go client and server.
1. Reports code coverage for Go client and server instructions.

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

Kubernets remains the deployment state source of truth, reflected by the
servers through per-instance informers with caching. `SetReplicaCount` updates
the Kubernetes control plane, but makes no attempt to presere any replica
counts after cluster teardown.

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
[style]: https://go.dev/wiki/CodeReviewComments
[client-go]: https://pkg.go.dev/k8s.io/client-go
