# Kubernetes Data Model

## Purpose

This document describes how to turn Kubernetes and telemetry data into a React Flow service map.

React Flow wants two arrays:

```ts
nodes: Node[]
edges: Edge[]
```

Your job is to normalize infra data into those structures.

## Node sources

Useful Kubernetes resources:

- `Namespace`
- `Service`
- `Deployment`
- `StatefulSet`
- `DaemonSet`
- `Pod`
- `Ingress`
- `Gateway`
- `HTTPRoute`
- `CronJob`
- `Job`

Recommended first version: represent workloads and external dependencies as nodes.

## Node identity

Use stable IDs.

Recommended:

```text
<cluster>/<namespace>/<kind>/<name>
```

Example:

```text
homelab/prod/Deployment/checkout-api
homelab/prod/StatefulSet/postgres
external/stripe-api
```

## React Flow node shape

```ts
import type { Node } from '@xyflow/react';

export function toReactFlowNode(service: ServiceGraphNode): Node {
  return {
    id: service.id,
    type: 'service',
    position: { x: 0, y: 0 },
    data: {
      label: service.name,
      namespace: service.namespace,
      kind: service.kind,
      status: service.status,
      metrics: service.metrics,
    },
  };
}
```

Run layout after this to assign real positions.

## Edge sources

The best edges come from runtime data, not static Kubernetes manifests.

Options:

### OpenTelemetry traces

Infer edges from spans:

```text
client service -> server service
```

Use attributes like:

- `service.name`
- `server.address`
- `http.route`
- `rpc.service`
- `db.system`
- `db.name`

### Cilium/Hubble

Infer edges from network flows:

```text
source workload -> destination workload
```

Useful labels:

- source namespace
- source pod/workload
- destination namespace
- destination pod/workload
- destination service
- protocol
- verdict

### Service mesh metrics

Istio/Linkerd/Envoy can provide service-to-service request metrics.

### Static fallback

If telemetry is not available, approximate edges from:

- environment variables
- service DNS references
- ingress backend references
- known database URLs
- app config

This is less reliable. Runtime telemetry is better.

## React Flow edge shape

```ts
import type { Edge } from '@xyflow/react';

export function toReactFlowEdge(dep: ServiceDependency): Edge {
  return {
    id: `${dep.source}->${dep.target}`,
    source: dep.source,
    target: dep.target,
    type: 'dependency',
    animated: dep.rps > 0,
    data: {
      protocol: dep.protocol,
      rps: dep.rps,
      latencyP95: dep.latencyP95,
      errorRate: dep.errorRate,
    },
  };
}
```

## Health model

A simple service status function:

```ts
function status(metrics: Metrics): 'healthy' | 'warning' | 'critical' | 'unknown' {
  if (metrics.errorRate == null) return 'unknown';
  if (metrics.errorRate > 0.05) return 'critical';
  if ((metrics.latencyP95 ?? 0) > 300) return 'warning';
  return 'healthy';
}
```

Tune thresholds per service class.

## Useful metrics

Per node:

- p50 latency
- p95 latency
- p99 latency
- requests per second
- error rate
- saturation / CPU / memory
- pod readiness
- restart count
- deployment age

Per edge:

- request rate
- p95 latency
- error rate
- protocol
- last seen timestamp

## API endpoint design

```http
GET /api/service-map?cluster=homelab&namespace=prod&window=15m
```

Response:

```json
{
  "generatedAt": "2026-05-02T04:00:00Z",
  "window": "15m",
  "nodes": [],
  "edges": []
}
```

## Caching

Service maps can be expensive to calculate. Cache graph snapshots.

Recommended:

- topology cache: 5 minutes
- metrics cache: 15-30 seconds
- graph response cache: 15-30 seconds

If using Kubernetes watches, update topology incrementally.

## Security

Do not expose secrets or sensitive env vars in node metadata.

Avoid showing:

- Secret values
- full connection strings
- tokens
- private endpoints unless user is authenticated
- cloud account IDs if public-facing

## First implementation path

1. Hardcode sample nodes/edges.
2. Add ELK layout.
3. Add custom service nodes.
4. Add custom dependency edges.
5. Add a mock `/api/service-map` endpoint.
6. Replace mock data with Kubernetes resources.
7. Add telemetry-derived edges.
8. Add metrics and health coloring.
