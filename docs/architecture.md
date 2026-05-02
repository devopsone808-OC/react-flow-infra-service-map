# Architecture

## Goal

Build a Maple-style service map that shows infrastructure components and runtime service dependencies as an interactive graph.

The UX target:

- dark dashboard canvas
- service nodes as compact metric cards
- colored dependency edges
- zoom/pan/drag interaction
- minimap
- details panel when a service is selected
- generated from Kubernetes and telemetry data

## High-level stack

```text
Kubernetes / Telemetry
        |
        v
Graph Builder API
        |
        v
React/Next.js UI
        |
        v
@xyflow/react canvas
```

## Frontend

Recommended:

- Next.js + TypeScript
- `@xyflow/react` for graph rendering
- Tailwind CSS for styling
- shadcn/ui for dashboard chrome
- `elkjs` for automatic layout
- Lucide React for icons

Primary components:

```text
app/service-map/page.tsx
components/service-map/ServiceMapCanvas.tsx
components/service-map/ServiceNode.tsx
components/service-map/DependencyEdge.tsx
components/service-map/ServiceDetailsPanel.tsx
lib/service-map/layout.ts
lib/service-map/graph-types.ts
```

## Backend / data layer

You need a normalized graph endpoint:

```http
GET /api/service-map?namespace=prod
```

Response shape:

```json
{
  "nodes": [
    {
      "id": "checkout-api",
      "type": "service",
      "name": "checkout-api",
      "namespace": "prod",
      "kind": "Deployment",
      "metrics": {
        "p50": 12,
        "p95": 80,
        "p99": 180,
        "rps": 240,
        "errorRate": 0.02,
        "apdex": 0.94
      }
    }
  ],
  "edges": [
    {
      "id": "checkout-api->postgres",
      "source": "checkout-api",
      "target": "postgres",
      "protocol": "tcp",
      "rps": 120,
      "latencyP95": 35,
      "errorRate": 0.01
    }
  ]
}
```

## Data sources

### Kubernetes resources

Use these for topology:

- Namespace
- Service
- Deployment
- StatefulSet
- DaemonSet
- Pod
- Ingress / Gateway / HTTPRoute
- ConfigMap / Secret references, if useful

### Runtime dependencies

Use these for actual service-to-service edges:

- OpenTelemetry traces: client span -> server span
- Cilium/Hubble flows: source workload -> destination workload
- Service mesh telemetry: Istio/Linkerd/Envoy metrics
- Prometheus metrics, if labels are consistent

## Recommended graph-building pipeline

1. Pull Kubernetes objects.
2. Normalize workloads into service nodes.
3. Pull telemetry edges for a time window, e.g. last 15 minutes.
4. Merge K8s metadata onto telemetry nodes.
5. Compute health/latency/traffic attributes.
6. Run layout server-side or client-side.
7. Send React Flow-compatible nodes/edges to the UI.

## Why React Flow / XYFlow

React Flow gives you:

- draggable nodes
- custom node components
- custom edge components
- viewport pan/zoom
- minimap
- selection
- keyboard accessibility
- controls
- background grid/dots
- performance-oriented rendering

It does not give you the full Maple look by default. You supply that with custom nodes, edges, and styling.
