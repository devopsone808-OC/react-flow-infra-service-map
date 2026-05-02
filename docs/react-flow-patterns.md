# React Flow Patterns

## Package

Use the current package:

```bash
npm install @xyflow/react
```

Import the base styles:

```tsx
import '@xyflow/react/dist/style.css';
```

## Custom nodes

React Flow nodes are just React components. For an infra service map, each node should look like a compact service card.

Good service node content:

- service/workload name
- namespace/environment
- health indicator
- service kind: Deployment, StatefulSet, Service, External
- latency metrics
- throughput
- error rate
- small badges for protocol or owner

Recommended node width: `220px` to `300px`.

## Handles

Use left/right handles for a left-to-right topology:

```tsx
<Handle type="target" position={Position.Left} />
<Handle type="source" position={Position.Right} />
```

Use top/bottom handles for vertical graphs.

## Edge types

Built-in edge types:

- `default`
- `straight`
- `step`
- `smoothstep`
- `bezier`

For service maps, start with:

```ts
{
  type: 'smoothstep',
  animated: true,
}
```

Then graduate to a custom edge.

## Custom glowing edge

```tsx
import {
  BaseEdge,
  EdgeLabelRenderer,
  getSmoothStepPath,
  type EdgeProps,
} from '@xyflow/react';

export function DependencyEdge(props: EdgeProps) {
  const {
    id,
    sourceX,
    sourceY,
    targetX,
    targetY,
    sourcePosition,
    targetPosition,
    data,
    markerEnd,
  } = props;

  const [edgePath, labelX, labelY] = getSmoothStepPath({
    sourceX,
    sourceY,
    sourcePosition,
    targetX,
    targetY,
    targetPosition,
  });

  const color = edgeColor(data?.errorRate, data?.latencyP95);

  return (
    <>
      <BaseEdge
        id={`${id}-glow`}
        path={edgePath}
        style={{
          stroke: color,
          strokeWidth: 8,
          opacity: 0.18,
          filter: `drop-shadow(0 0 8px ${color})`,
        }}
      />
      <BaseEdge
        id={id}
        path={edgePath}
        markerEnd={markerEnd}
        style={{
          stroke: color,
          strokeWidth: 2,
        }}
      />
      <EdgeLabelRenderer>
        <div
          style={{
            position: 'absolute',
            transform: `translate(-50%, -50%) translate(${labelX}px,${labelY}px)`,
            pointerEvents: 'all',
          }}
          className="rounded-md border border-zinc-800 bg-black/80 px-2 py-1 text-[10px] text-zinc-300"
        >
          {data?.rps ? `${data.rps}/s` : ''}
        </div>
      </EdgeLabelRenderer>
    </>
  );
}

function edgeColor(errorRate?: number, latencyP95?: number) {
  if ((errorRate ?? 0) > 0.05) return '#ef4444';
  if ((latencyP95 ?? 0) > 300) return '#f59e0b';
  return '#22d3ee';
}
```

Register it:

```tsx
const edgeTypes = {
  dependency: DependencyEdge,
};

<ReactFlow edgeTypes={edgeTypes} />
```

Use it:

```ts
{
  id: 'api-postgres',
  source: 'api',
  target: 'postgres',
  type: 'dependency',
  data: {
    rps: 120,
    latencyP95: 42,
    errorRate: 0.003,
  },
}
```

## Background

Maple-style canvas usually uses a subtle dotted background.

```tsx
<Background color="#27272a" gap={16} size={1} />
```

For a darker look:

```tsx
<div className="h-screen bg-[radial-gradient(circle_at_center,_#18181b,_#050505)]">
  <ReactFlow>...</ReactFlow>
</div>
```

## Minimap

```tsx
<MiniMap
  pannable
  zoomable
  nodeColor={(node) => {
    if (node.data?.status === 'critical') return '#ef4444';
    if (node.data?.status === 'warning') return '#f59e0b';
    return '#22d3ee';
  }}
/>
```

## Layout options

For infrastructure topology, use automatic layout.

### ELK

Best for complex service graphs.

Good settings:

```ts
{
  'elk.algorithm': 'layered',
  'elk.direction': 'RIGHT',
  'elk.spacing.nodeNode': '60',
  'elk.layered.spacing.nodeNodeBetweenLayers': '120',
}
```

### Dagre

Simpler and lighter.

Good if your graph is mostly a directed acyclic dependency chain.

### Manual plus saved positions

For dashboards, a useful pattern is:

1. Use ELK for initial layout.
2. Let users drag nodes.
3. Save positions by namespace/environment.
4. Reuse saved positions on reload.

## Interaction

Recommended interactions:

- click node: open details panel
- hover edge: show latency/rps tooltip
- click edge: filter traces/logs for dependency
- namespace dropdown
- environment dropdown
- time range selector
- search service by name
- fit-to-view button
- highlight upstream/downstream dependencies

## Performance notes

- Memoize custom nodes.
- Avoid huge inline objects in node `data` if frequently updating.
- Update metrics separately from topology when possible.
- For very large graphs, cluster/group by namespace or owner.
- Consider progressive disclosure: collapsed namespaces, expandable service groups.
