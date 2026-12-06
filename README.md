# inkflow

A flowchart renderer with publication-grade aesthetics. Feed it flowchart code, get print-ready SVG.

**Live design preview:** https://endlessyoung.github.io/inkflow/

**SDD status: M1 — design prototype, awaiting review.**

| Phase | Artifact |
|---|---|
| M0 Spec | [`specs/001-renderer/spec.md`](specs/001-renderer/spec.md) |
| M1 UI Design | [`design/prototype.html`](design/prototype.html) · [`design/tokens.css`](design/tokens.css) |
| M2 Plan | pending review gate |
| M3 Tasks | pending |
| M4 Implementation | pending |

## View the design

Open `design/prototype.html` in a browser (no build step, no server needed).
Toggle `Paper / Night` top-right; hover nodes to see adjacency highlight.

## Input language (target)

```mermaid
flowchart TB
  %% Agent loop
  P([Prompt]) --> T[Reason]:::slate
  T --> A[Call tool] --> O[Observe]
  O --> D{Done?}
  D -->|no| T
  D -->|yes| F([Final answer]):::accent
```
