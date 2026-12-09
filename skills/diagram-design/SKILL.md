---
name: diagram-design
description: Generate self-contained HTML architecture diagrams from a codebase. Reads the repository (manifests, entry points, services, infra config) and draws architecture, layer stack, dependency graph, deployment, or sequence diagrams as a single HTML file with inline SVG and an editorial design system. Use when asked to diagram, visualize, or document a codebase's architecture.
license: MIT
metadata:
  version: "3.0-slim"
---

# Diagram Design — architecture from a codebase

Create diagrams as self-contained HTML files with inline SVG and an editorial design system. Five visual types, all aimed at explaining a software system.

---

## 1. Philosophy

**The highest-quality move is usually deletion.**

- Every node represents a distinct idea. Two nodes that always travel together are one node.
- Every connection carries information. If the relationship is obvious from layout, remove the line.
- `accent` is **editorial, not a flag.** 1–2 focal nodes per diagram.
- The schematic is done when nothing can be removed.

**Target density: 4/10.** Above 9 nodes, it's probably two diagrams (overview + detail).

---

## 2. When to use

Use when a reader will learn more about the system from a picture than from prose. Don't draw lists of things (use a table) or one-shape "diagrams" (write the sentence).

---

## 3. Selecting the visual type

| If you're showing… | Use | Reference |
|---|---|---|
| Components + connections in one snapshot (services, apps, stores, external APIs) | **Architecture** (default) | [diagram-types.md § Architecture](references/diagram-types.md#architecture) |
| Stacked abstraction levels (UI → API → domain → persistence) | **Layer stack** | [diagram-types.md § Layer Stack](references/diagram-types.md#layer-stack) |
| What depends on what across packages/modules, with fan-in or cycles | **Dependency graph** | [diagram-types.md § Dependency Graph](references/diagram-types.md#dependency-graph) |
| Where software runs — environments, hosts, pods, replicas, ports | **Deployment** | [diagram-types.md § Deployment](references/diagram-types.md#deployment) |
| Time-ordered calls between components for one request/flow | **Sequence** | [diagram-types.md § Sequence](references/diagram-types.md#sequence) |

**Always read the chosen type's section in `references/diagram-types.md` before drawing.** If unsure, pick Architecture.

**Confirm before drawing.** State in one short message: the chosen type, the canvas size, and anything the complexity budget (§7) forces out. If the user is reachable, let them redirect; otherwise proceed and note assumptions beside the deliverable.

---

## 4. Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| Dark mode + cyan/purple glow | Looks "technical" without design decisions |
| Mono font for everything | Mono is for ports, commands, URLs. Names go in Geist sans. |
| Identical boxes for every node | Erases hierarchy |
| Legend floating inside the diagram | Collides with nodes |
| Arrow labels with no masking rect | Bleeds through the line |
| Shadows, `rounded-2xl` | Borders, not shadows; radius 6–10px max |
| Accent on every "important" node | 1–2 accents, not a signaling system |
| Hover-only / hidden details | The static frame must carry every fact |
| One box per source file | Diagram components, not the file tree |
| Any breach of the §6 connector rules | Automatic fail |

---

## 5. Design system

[`references/design-system.md`](references/design-system.md) is the single source of truth for colors, typography, and tokens. This file names semantic roles only:

| Role | Purpose |
|---|---|
| `paper`, `paper-2` | Page bg and container bg |
| `ink` | Primary text / stroke |
| `muted`, `soft` | Secondary text, default arrows, sublabels |
| `rule`, `rule-solid` | Hairline borders |
| `accent`, `accent-tint` | 1–2 focal elements per diagram |
| `link` | HTTP/API calls, external arrows |

Snippets write roles as placeholders (`{ink}`, `{ink @ 0.40}`, `{node-name}`, `{sublabel}`…). Resolve every placeholder against `design-system.md` before emitting. Node treatments (focal, backend, store, external, input, optional, security): [design-system.md § Node type → treatment](references/design-system.md#node-type--treatment).

**Typography:** Instrument Serif for the H1 title, Geist sans 600 for node names, Geist Mono for sublabels, eyebrows, and arrow labels.

---

## 6. Core SVG primitives

Exact markup (background, markers, node box, arrow label, legend): [`references/design-system.md` § Core SVG primitives](references/design-system.md#core-svg-primitives). The templates already define the background and the `arrow`, `arrow-accent`, `arrow-link` markers.

- **Arrows:** `muted` by default, `accent` for the headline path, `link` for HTTP/API and external calls, dashed `5,4` for optional/async/return. Draw arrows before boxes.
- **Node box:** opaque paper mask rect, then the styled box at `rx=6`, a rectangular type tag at `rx=2`, the name in Geist 600, and a Geist Mono sublabel.

### Mandatory connector rules

1. **Orthogonal only.** Rounded right-angle elbows at `r=8` (`r=6` minimum); a straight `<line>` only when both ends share x or y.
2. **Label gap.** Arrow labels (≤14 chars, all caps) sit on an opaque mask 6–10px from their stroke, never on the line.
3. **No overlaps.** Offset parallel routes by ≥12px; use the bridge/hop at a single crossing.
4. **Fan attach points.** Connectors on one box edge each get their own point at `L * k / (N + 1)`, ≥12px apart.
5. **No transit behind a non-endpoint box.** Reroute.
6. **Mask before node.** A label mask must not overlap a node drawn after it.

---

## 7. Layout, size & budget

Structural geometry sits on a 4px grid. Allowed values and page layout: [`references/design-system.md` § Layout](references/design-system.md#layout--spacing).

**Canvas size** (sets the `viewBox`):

| Preset | viewBox | Use |
|---|---|---|
| `doc-inline` (default) | `0 0 960 600` | README, blog post |
| `doc-wide` | `0 0 1280 720` | Wiki, full-width docs |
| `fit` | content bbox rounded up to 4, + 40px margin, + 60px legend strip | Anything else |

**Type ramp:** title 28 · node name 12 · sublabel 9 · arrow label 8 · eyebrow 8.

**Narrow screens:** wrap the SVG in `<div class="diagram-container">` with `overflow-x: auto`, and set `svg { width: 100%; min-width: <viewBox width>px; }`. In `@media print` release both (`overflow-x: visible; min-width: 0`).

**Complexity budget:** max 9 nodes, 12 arrows, 2 accent elements. Per-type limits are in `design-system.md`. Over budget → split into overview + detail.

---

## 8. Summary cards (full variant only)

Don't use 3 identical cards. Vary widths (`1.1fr 1fr 0.9fr`), white background, 1px `rule` border, 6px radius, no shadow. Markup: [design-system.md § Summary Card Pattern](references/design-system.md#summary-card-pattern).

---

## 9. Pre-output checklist

- [ ] Right type for the question (§3)? Read its section in `diagram-types.md`?
- [ ] Every node and edge traced to something real in the code (§11)? Nothing invented?
- [ ] Can any node, arrow, or label be removed or merged?
- [ ] Accent on ≤2 elements? Legend covers exactly the types used? Within budget (§7)?
- [ ] `python3 scripts/self_check.py <file>` passes (accessible SVG, single-file safety, text fit, content inside viewBox).
- [ ] `python3 scripts/verify_geometry.py <file>` passes (all six §6 connector rules, no box overlaps).
- [ ] Arrows drawn before boxes; every arrow label on an opaque `fill="{paper}"` rect; legend is a horizontal bottom strip.
- [ ] `min-width` equals the viewBox width, inside a local `overflow-x: auto` wrapper.
- [ ] Names in Geist sans; ports, paths, and URLs in Geist Mono; title in Instrument Serif.

---

## 10. Templates & workflow

| Variant | Template | When |
|---|---|---|
| **Minimal light** (default) | `assets/template.html` | Diagram + title, screenshot-ready |
| **Minimal dark** | `assets/template-dark.html` | Dark docs, slides |
| **Full editorial** | `assets/template-full.html` | Diagram + summary cards for a write-up |

One worked example per type lives in `assets/example-<type>.html` (light). Apply the dark or full template for those variants.

1. Copy the closest template next to the deliverable.
2. Read the type's section in `references/diagram-types.md`.
3. Replace the eyebrow, h1, and SVG body. Replace `[diagram-slug]` with the file slug and fill `<title>` / `<desc>`.
4. From this skill's directory run `python3 scripts/self_check.py <file>` and `python3 scripts/verify_geometry.py <file>`. Apply each finding as written (they name the part and the px to move), then rerun until clean.
5. Optional: open the file in a browser and look for clipped text, stray labels, crossing connectors, and uneven gaps. Fix by restructuring, at most twice. If you cannot view it, say "automated checks passed; not visually reviewed".
6. Run the §9 checklist.

---

## 11. From codebase to diagram

Read the repository before drawing; the diagram must be bounded by what the code says.

1. **Survey.** Read the README, manifests (`package.json`, `pyproject.toml`, `go.mod`, `pom.xml`, `Cargo.toml`, …), top-level directories, and entry points (`main`, `cmd/`, `app/`, server bootstrap).
2. **Find the components.** Deployable units (services, apps, workers, CLIs), datastores and queues (ORM config, migrations, connection strings), external APIs (SDK clients, base URLs), and infra (`Dockerfile`, `docker-compose.yml`, Kubernetes/Helm, Terraform, CI deploy jobs).
3. **Find the edges.** HTTP routes and clients, RPC/gRPC stubs, queue publish/consume, DB reads/writes, imports between packages. Label edges with protocol or port (`HTTPS`, `GRPC`, `SQL`, `KAFKA`).
4. **Collapse.** Group files into components; group minor helpers into their owner. Pick the 1–2 focal components (the core the reader must understand) for `accent`.
5. **Pick the type** (§3) and check the budget. If the system is bigger, draw an overview plus one detail diagram.
6. **Never invent.** Don't add a cache, gateway, or queue the code doesn't show. Mark anything inferred (e.g. from config only) with a dashed stroke and say so in your report.

Name the output `docs/architecture.html` (or the path the user asks for) and report the sources you read for each component.

---

## 12. Output

Always produce a single self-contained `.html` file: embedded CSS (no external resources except Google Fonts), inline SVG, no JavaScript.

### Accessible SVG contract

1. `<svg>` carries `role="img"` and `aria-labelledby` naming its `<title>` and `<desc>`.
2. `<title>` is the first child of `<svg>`, before `<defs>`.
3. IDs are `<slug>-title` / `<slug>-desc`, the slug matching the file; never bare `title` / `desc`.
4. `<title>` is the subject's short name, ≤60 characters.
5. `<desc>` is one sentence about the content, not the geometry.
