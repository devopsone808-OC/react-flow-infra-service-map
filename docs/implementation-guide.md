# Implementation Guide

## 1. Create the app

```bash
npx create-next-app@latest infra-service-map --ts --tailwind --eslint --app
cd infra-service-map
npm install @xyflow/react elkjs lucide-react
```

Import React Flow styles once, usually in `app/globals.css` or the service map component:

```css
@import '@xyflow/react/dist/style.css';
```

## 2. Define graph types

```ts
export type ServiceMetric = {
  p50?: number;
  p95?: number;
  p99?: number;
  rps?: number;
  errorRate?: number;
  apdex?: number;
};

export type ServiceNodeData = {
  label: string;
  namespace: string;
  kind: 'Deployment' | 'StatefulSet' | 'DaemonSet' | 'Service' | 'External';
  status: 'healthy' | 'warning' | 'critical' | 'unknown';
  metrics: ServiceMetric;
};

export type DependencyEdgeData = {
  protocol?: 'http' | 'grpc' | 'tcp' | 'udp';
  rps?: number;
  latencyP95?: number;
  errorRate?: number;
};
```

## 3. Create a custom service node

```tsx
import { Handle, Position, type NodeProps } from '@xyflow/react';
import { Server } from 'lucide-react';
import type { ServiceNodeData } from '@/lib/service-map/graph-types';

export function ServiceNode({ data, selected }: NodeProps<ServiceNodeData>) {
  return (
    <div
      className={[
        'min-w-56 rounded-xl border bg-zinc-950/90 p-3 text-zinc-100 shadow-2xl',
        selected ? 'border-cyan-400 shadow-cyan-500/30' : 'border-zinc-800',
      ].join(' ')}
    >
      <Handle type="target" position={Position.Left} className="!bg-cyan-400" />
      <Handle type="source" position={Position.Right} className="!bg-cyan-400" />

      <div className="flex items-center gap-2">
        <Server className="h-4 w-4 text-cyan-300" />
        <div>
          <div className="font-medium">{data.label}</div>
          <div className="text-xs text-zinc-500">{data.namespace} / {data.kind}</div>
        </div>
      </div>

      <div className="mt-3 grid grid-cols-3 gap-2 text-xs">
        <Metric label="P95" value={`${data.metrics.p95 ?? '-'}ms`} />
        <Metric label="RPS" value={String(data.metrics.rps ?? '-')} />
        <Metric label="ERR" value={`${((data.metrics.errorRate ?? 0) * 100).toFixed(1)}%`} />
      </div>
    </div>
  );
}

function Metric({ label, value }: { label: string; value: string }) {
  return (
    <div className="rounded-lg border border-zinc-800 bg-zinc-900/80 px-2 py-1">
      <div className="text-[10px] text-zinc-500">{label}</div>
      <div className="font-mono text-cyan-200">{value}</div>
    </div>
  );
}
```

## 4. Register node types

```tsx
import { ReactFlow, Background, Controls, MiniMap } from '@xyflow/react';
import { ServiceNode } from './ServiceNode';

const nodeTypes = {
  service: ServiceNode,
};

export function ServiceMapCanvas({ nodes, edges }) {
  return (
    <div className="h-screen w-full bg-black">
      <ReactFlow
        nodes={nodes}
        edges={edges}
        nodeTypes={nodeTypes}
        fitView
      >
        <Background color="#27272a" gap={16} />
        <MiniMap />
        <Controls />
      </ReactFlow>
    </div>
  );
}
```

## 5. Add ELK auto-layout

Use ELK to position the nodes before passing them to React Flow.

```ts
import ELK from 'elkjs/lib/elk.bundled.js';
import type { Edge, Node } from '@xyflow/react';

const elk = new ELK();

export async function layoutGraph(nodes: Node[], edges: Edge[]) {
  const graph = {
    id: 'root',
    layoutOptions: {
      'elk.algorithm': 'layered',
      'elk.direction': 'RIGHT',
      'elk.spacing.nodeNode': '60',
      'elk.layered.spacing.nodeNodeBetweenLayers': '120',
    },
    children: nodes.map((node) => ({
      id: node.id,
      width: 260,
      height: 120,
    })),
    edges: edges.map((edge) => ({
      id: edge.id,
      sources: [edge.source],
      targets: [edge.target],
    })),
  };

  const result = await elk.layout(graph);

  return nodes.map((node) => {
    const layoutNode = result.children?.find((child) => child.id === node.id);
    return {
      ...node,
      position: {
        x: layoutNode?.x ?? 0,
        y: layoutNode?.y ?? 0,
      },
    };
  });
}
```

## 6. Build custom edges

Use custom edges when you want traffic-colored glowing connections.

- Green: healthy
- Yellow: elevated latency
- Red: high error rate
- Blue/cyan: normal internal service traffic
- Purple: external calls

See [`react-flow-patterns.md`](react-flow-patterns.md) for details.

## 7. Add details panel

When a node is selected, show:

- service name
- namespace
- deployment status
- owning team
- p50/p95/p99 latency
- RPS
- error rate
- pods ready/desired
- recent deploy SHA
- related alerts/logs/traces links

## 8. Feed real data

Start static. Then wire dynamic data:

1. Kubernetes API for services/workloads.
2. Prometheus/OpenTelemetry for metrics.
3. Hubble/Cilium or traces for edges.
4. Cache graph snapshots every 30-60 seconds.
5. Let the UI poll or use SSE/WebSockets.
