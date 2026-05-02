# React Flow Infra Service Map

A concise reference for reproducing the Maple-style Kubernetes service map UI: connected service nodes, glowing dependency edges, dark infra dashboard styling, minimap, and optional auto-layout.

## What Maple appears to use

Maple's service map page exposes React Flow / XYFlow DOM classes:

- `react-flow__viewport`
- `xyflow__viewport`
- `react-flow__edges`
- `react-flow__nodes`
- React Flow accessibility text: `Press enter or space to select a node...`

That points to **React Flow**, now published as **`@xyflow/react`**, for the node-link canvas.

The polished look comes from custom implementation on top of the graph library:

- custom React node cards
- custom edges with glow/color/animation
- dark theme styling
- graph auto-layout
- Kubernetes/service telemetry as the data source

## Recommended stack

Core UI:

- **React / Next.js** — app framework
- **TypeScript** — type-safe graph models
- **`@xyflow/react`** — node graph canvas
- **Tailwind CSS** — styling utility layer
- **shadcn/ui** — panels, sidebars, sheets, tabs, buttons
- **Lucide React** — icons

Graph/layout:

- **`elkjs`** — automatic graph layout, best for service dependency maps
- Alternative: **`dagre`** — simpler directed graph layout
- Optional: **D3** — force simulation or custom geometry

Infra/service data:

- Kubernetes API: Services, Deployments, Pods, Ingresses, Namespaces
- OpenTelemetry traces/metrics for runtime dependencies
- Prometheus for latency/throughput/error rate metrics
- Cilium/Hubble if available for network-flow-derived service edges

## Install

```bash
npm install @xyflow/react elkjs lucide-react
```

For a full app:

```bash
npx create-next-app@latest infra-service-map --ts --tailwind --eslint --app
cd infra-service-map
npm install @xyflow/react elkjs lucide-react
```

## Minimal React Flow example

```tsx
import '@xyflow/react/dist/style.css';

import {
  ReactFlow,
  Background,
  Controls,
  MiniMap,
} from '@xyflow/react';

const nodes = [
  {
    id: 'api',
    position: { x: 0, y: 100 },
    data: { label: 'api-gateway' },
    type: 'default',
  },
  {
    id: 'db',
    position: { x: 300, y: 100 },
    data: { label: 'postgres' },
    type: 'default',
  },
];

const edges = [
  {
    id: 'api-db',
    source: 'api',
    target: 'db',
    type: 'smoothstep',
    animated: true,
  },
];

export function ServiceMap() {
  return (
    <ReactFlow nodes={nodes} edges={edges} fitView>
      <Background />
      <MiniMap />
      <Controls />
    </ReactFlow>
  );
}
```

## Documents

- [`docs/architecture.md`](docs/architecture.md) — recommended architecture
- [`docs/implementation-guide.md`](docs/implementation-guide.md) — step-by-step build plan
- [`docs/react-flow-patterns.md`](docs/react-flow-patterns.md) — custom nodes, edges, layout patterns
- [`docs/kubernetes-data-model.md`](docs/kubernetes-data-model.md) — mapping Kubernetes/telemetry into graph data
- [`docs/maple-style-checklist.md`](docs/maple-style-checklist.md) — visual checklist for the polished UI

## Short version

Use `@xyflow/react` for the canvas. Use `elkjs` to position services. Render services as custom React node components. Render service dependencies as custom glowing edges. Feed it Kubernetes resources plus telemetry-derived edges.
