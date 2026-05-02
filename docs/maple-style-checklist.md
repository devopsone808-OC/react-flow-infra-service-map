# Maple-Style UI Checklist

Use this as a design checklist when recreating the Maple-style service map.

## Canvas

- Dark background, nearly black
- Subtle dotted or grid background
- Smooth zoom/pan
- Fit-to-view on initial load
- Controls in a low-noise corner
- Minimap in lower right or lower left

## Nodes

Service nodes should look like infra cards, not generic flowchart boxes.

Recommended properties:

- rounded corners
- dark translucent background
- thin border
- selected state glow
- service icon
- service name
- namespace/environment label
- health badge
- metric chips
- small typography

Example metric chips:

```text
P50  12ms
P95  45ms
P99  120ms
RPS  1.2k/s
ERR  0.2%
```

## Edges

Edges are where the UI starts to feel premium.

Use:

- `smoothstep` or custom smooth path
- color by health/latency/protocol
- glow layer beneath main stroke
- subtle animation for active traffic
- optional labels for RPS or latency

Suggested colors:

```text
healthy/internal: cyan
warning/slow: amber
critical/errors: red
external: purple
database: emerald
message queue: blue
```

## Details panel

Clicking a node should open a side panel with:

- service name
- namespace
- kind
- owner/team
- current health
- latency percentiles
- throughput
- error rate
- pod readiness
- recent deploy/version
- upstream dependencies
- downstream dependencies
- links to logs/traces/dashboard

## Toolbar

Useful controls:

- cluster selector
- namespace selector
- environment selector
- time window selector
- search box
- layout refresh
- fit view
- show/hide external dependencies
- show/hide low-traffic edges
- health filter

## Data behavior

- Runtime dependencies should come from traces or network telemetry.
- Kubernetes resources should enrich nodes, not be the only edge source.
- Edge thickness can represent traffic volume.
- Edge color can represent health or latency.
- Node border/glow can represent status.
- Use stale indicators if metrics are old.

## UX details that matter

- Preserve user-dragged node positions.
- Highlight upstream/downstream path on hover or selection.
- Dim unrelated nodes when one node is selected.
- Keep labels readable at normal zoom.
- Hide noisy metrics when zoomed out.
- Use tooltips for edge details.
- Avoid overwhelming the user with every pod; aggregate by service/workload first.

## First pass visual target

A good first version should include:

- React Flow canvas
- custom dark service node
- glowing custom dependency edge
- ELK layout
- minimap
- selected service details panel
- mocked Kubernetes service graph data

Once that works, wire it to real Kubernetes and telemetry.
