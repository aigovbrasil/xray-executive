# X-RAY SUITE · xray-executive-artifacts-v1

---
name: executive-artifact-system
description: >
  Unified executive artifact system — McKinsey/PMO design across ALL formats:
  PDF playbooks, React/HTML dashboards, XLSX reports, algorithmic visualizations.
  Same palette, typography and hierarchy guaranteed across every output.

  ALWAYS trigger for: "make a PDF", "create a playbook", "executive PDF",
  "client deliverable", "build a dashboard", "execution cockpit", "strategy dashboard",
  "create Excel", "XLSX report", "same design", "McKinsey style", "board-ready",
  "consulting grade", "professional format", "artefato executivo", "entregável",
  "playbook", "cockpit", "relatório executivo", "mesmo design", "mesmo estilo".

  Also trigger when a structured plan (sprints, objectives, capacity, priorities)
  exists and user wants it transformed into any visual or document format.
---

# Executive Artifact System
## Design-Consistent Multi-Format Production Engine

Produces PDF playbooks, React dashboards, XLSX reports, and algorithmic
visualizations that share one visual identity: McKinsey / Executive PMO.

---

## 0. Read First — Decision Tree

```
User request
    │
    ├── PDF / Playbook / Client document?   → Phase 2A (PDF)
    ├── Dashboard / Web / Interactive?      → Phase 2B (React/HTML)
    ├── Spreadsheet / Data / XLSX?          → Phase 2C (XLSX)
    ├── Chart / Visualization / Art?        → Phase 2D (Algorithmic Art)
    └── Multiple formats?                   → All relevant phases, shared token file
```

Before producing ANY format, always execute **Phase 1 — Design Token Extraction**.
This guarantees visual consistency across all outputs in the same project.

---

## 1. Design Tokens (Universal — apply to ALL formats)

### 1.1 Color Palette

| Token | Hex | Usage |
|---|---|---|
| `NAVY` | `#1A2744` | Primary headers, objective cards, section anchors |
| `SLATE` | `#2E3F5C` | Sprint bands, secondary structure, table alt-rows |
| `ACCENT` | `#2563EB` | CTAs, progress bars, accent rules, chips |
| `ACCENT_SOFT` | `#DBEAFE` | Callout backgrounds, highlight bands |
| `CHARCOAL` | `#374151` | Body text, risk table headers |
| `MID_GRAY` | `#6B7280` | Metadata, captions, muted labels |
| `LIGHT_GRAY` | `#F3F4F6` | Alternating rows, panel backgrounds |
| `BORDER` | `#D1D5DB` | Dividers, table grids, thin rules |
| `RED_SOFT/TEXT` | `#FEE2E2 / #B91C1C` | Overload, risk, blocker states |
| `GREEN_SOFT/TEXT` | `#D1FAE5 / #065F46` | Safe, validated, completed states |
| `AMBER_SOFT/TEXT` | `#FEF3C7 / #92400E` | Warning, attention, risk states |

### 1.2 Typography Scale

| Level | Size | Weight | Usage |
|---|---|---|---|
| Cover Title | 32–36pt | Bold | Cover/hero only |
| Section Title | 14–15pt | Bold | PageHeaderBand, section anchors |
| Sub-section | 10.5–11pt | Bold | Card headers, sprint titles |
| Body | 9pt | Regular | All body content |
| Caption/Label | 7–8pt | Regular/Bold | Metadata, chips, eyebrows |
| Table Header | 7.5pt | Bold | ALL table headers, uppercase preferred |

**Font stack:** Helvetica (PDF) · Inter/system-ui (web) · Calibri (XLSX)

### 1.3 Structural Language

| Component | Description | All Formats |
|---|---|---|
| `PageHeaderBand` | Full-width band: LIGHT_GRAY bg + 3px ACCENT left bar + NAVY title | ✓ |
| `SprintBand` | SLATE bg + ACCENT left bar + white sprint title + right meta | ✓ |
| `ObjectiveCard` | NAVY header row + structured body with key-value pairs | ✓ |
| `CalloutBox` | Colored bg + 3px left border (ACCENT/AMBER/RED/GREEN) | ✓ |
| `StatusChip` | Rounded pill: ok=GREEN / warn=AMBER / risk=RED / out=GRAY | ✓ |
| `DataTable` | NAVY header + alternating LIGHT_GRAY rows + BORDER grid | ✓ |
| `CapacityBar` | Segmented horizontal bar with legend | PDF + Web |

### 1.4 Layout Rules

| Rule | Value |
|---|---|
| Page margins (PDF) | 18mm left/right · 20mm top · 18mm bottom |
| Content width | A4: ~174mm · Web: max-width 1280px |
| Whitespace unit | 4px / 1mm base unit, multiples of 4 |
| Table cell padding | 5–8px vertical · 8px horizontal |
| Section spacing | 8–10mm between sections |
| Cover: always full-bleed NAVY background | No exceptions |

---

## 2A. Phase — PDF Playbook

### Tools required
- Read `/mnt/skills/public/pdf/SKILL.md` first
- `reportlab` (Python) — install: `pip install reportlab --break-system-packages`

### PDF Architecture

```python
# Core structure — always follow this pattern
class PlaybookDoc(BaseDocTemplate):
    # Two templates: 'cover' (full-bleed, no header/footer)
    #               'main'  (with header/footer decoration)

def _draw_cover_page(canv, doc):
    # Full A4 NAVY background
    # Geometric right-side blocks in #1E3A5F / #243352
    # Top ACCENT stripe (6mm)
    # Eyebrow tag: ACCENT rect + white bold text
    # Title: 36pt Helvetica-Bold WHITE
    # Subtitle: 24pt #93C5FD
    # Accent rule: 1.5pt ACCENT line
    # Meta blocks: HORIZON / CAPACITY / SPRINTS
    # Bottom band: #111827 with confidential label

def _draw_page_decor(canv, doc):
    # Top: 2pt ACCENT rule + NAVY title left + MID_GRAY date right
    # Bottom: 0.5pt BORDER rule + confidential left + page N right
```

### Required Components (always build as reusable functions)

```python
section_header(label, title)   # PageHeaderBand flowable
SprintBand(n, title, dates, h) # Colored sprint header
objective_card(n, title, ...)  # Objective with NAVY header
callout_box(title, lines, status)  # status: blue|warn|ok|risk
simple_table(headers, rows, col_widths, hdr_bg)
StatusChip(text, status)
```

### Section Order (canonical)

1. Cover page (full-bleed, no frame)
2. Table of Contents
3. F — Executive Summary (MVP + immediate next step)
4. A — Strategic Layer (objectives + out-of-scope)
5. B — Weekly Tactical (sprints + WIP rules)
6. C — Daily Operations (rules + daily agenda tables)
7. D — Capacity & Stress Test
8. E — Review & Replanning
9. G — Out / Deferred / Parked

### Output
- File: `[project_name]_Playbook.pdf` → `/mnt/user-data/outputs/`
- Call `present_files` after generation

---

## 2B. Phase — React/HTML Dashboard

### Tools required
- Read `/mnt/skills/public/frontend-design/SKILL.md` first
- Deliver as `.jsx` or `.html` artifact via `create_file` + `present_files`

### Dashboard Architecture

```
Layout: sidebar nav (Dashboard | Strategic | Weekly | Daily | Capacity | Review | Out)
├── Executive Header Band (always visible)
│   ├── Plan title · Horizon · Week · Today focus
│   ├── Execution status chip · Capacity status · Overload alert
│   └── Immediate next step (always 1, always visible)
├── Tab: Dashboard  → Summary of ALL layers
├── Tab: Strategic  → ObjectiveCard × 3 + OutOfScopePanel
├── Tab: Weekly     → PriorityCard × 3 + WipCounter + DeferredList
├── Tab: Daily      → DailyFocusPanel + status toggles + ExecutionQueue
├── Tab: Capacity   → CapacityGauge + StressTestPanel
├── Tab: Review     → ReviewLog + DecisionLog + ReplanningTriggers
└── Tab: Out        → OutOfScopePanel + ParkedItems + NotNowList
```

### CSS Design Tokens (web equivalent)

```css
:root {
  --navy: #1A2744;
  --slate: #2E3F5C;
  --accent: #2563EB;
  --accent-soft: #DBEAFE;
  --charcoal: #374151;
  --mid-gray: #6B7280;
  --light-gray: #F3F4F6;
  --border: #D1D5DB;
  --red-soft: #FEE2E2; --red-text: #B91C1C;
  --green-soft: #D1FAE5; --green-text: #065F46;
  --amber-soft: #FEF3C7; --amber-text: #92400E;
  --font: 'Inter', system-ui, sans-serif;
  --radius: 2px;  /* minimal, corporate — not rounded */
}
```

### UX Enforcement Rules (mandatory)

```
IF weekly work priorities > 3     → show WarningBand (AMBER)
IF critical daily priorities > 1  → show WarningBand (RED)
IF secondary daily priorities > 2 → show WarningBand (AMBER)
IF planned load > available        → show OverloadBanner (RED)
IF buffer < 20%                    → show RiskBadge (AMBER)
IF dependency blocked              → mark downstream items with RED chip
Deferred/parked items              → remove from active execution views
Always visible: 1 immediate next action + 1 critical focus
```

### Output
- File: `[project_name]_Dashboard.jsx` or `.html`
- Data model: separate `data.js` / `mockData.ts` file
- Call `present_files` after generation

---

## 2C. Phase — XLSX Report

### Tools required
- Read `/mnt/skills/public/xlsx/SKILL.md` first
- `openpyxl` (Python) — install: `pip install openpyxl --break-system-packages`

### XLSX Architecture

```
Workbook tabs (always this order):
├── 📋 Executive Summary  → MVP + capacity snapshot + status chips
├── 🎯 Strategic          → Objectives table + out-of-scope
├── 📅 Weekly Sprints     → Sprint table with conditional formatting
├── 📆 Daily Agenda       → Day-by-day table per sprint
├── ⚡ Capacity           → Load table + capacity bar (chart)
└── 🔍 Review             → Checklist + trigger table
```

### Excel Design (openpyxl equivalents)

```python
# Colors (use PatternFill)
NAVY_FILL    = PatternFill("solid", fgColor="1A2744")
SLATE_FILL   = PatternFill("solid", fgColor="2E3F5C")
ACCENT_FILL  = PatternFill("solid", fgColor="2563EB")
LIGHT_FILL   = PatternFill("solid", fgColor="F3F4F6")
RED_FILL     = PatternFill("solid", fgColor="FEE2E2")
GREEN_FILL   = PatternFill("solid", fgColor="D1FAE5")
AMBER_FILL   = PatternFill("solid", fgColor="FEF3C7")

# Fonts (white for dark headers, navy for body)
HDR_FONT   = Font(name="Calibri", bold=True, color="FFFFFF", size=9)
BODY_FONT  = Font(name="Calibri", size=9, color="374151")
TITLE_FONT = Font(name="Calibri", bold=True, size=14, color="1A2744")

# Table header row: NAVY fill + white bold font + thin BORDER grid
# Alt rows: LIGHT_GRAY fill
# Status cells: conditional fill (RED/AMBER/GREEN) based on value
```

### Output
- File: `[project_name]_Report.xlsx` → `/mnt/user-data/outputs/`
- Call `present_files` after generation

---

## 2D. Phase — Algorithmic Visualization

### Tools required
- Read `/mnt/skills/examples/algorithmic-art/SKILL.md` first
- Deliver as `.html` artifact with embedded p5.js or D3

### Visualization Types & When to Use

| Type | Use case | Library |
|---|---|---|
| Capacity flow field | Sprint load over time as particle system | p5.js |
| Sprint Gantt | Timeline with sprint bands | D3 / SVG |
| Priority matrix | 2×2 or 3×3 with status chips | SVG inline |
| Dependency graph | Node-link diagram of project deps | D3 force |
| Progress radials | Circular progress per objective | SVG / p5.js |

### Design Constraints (algorithmic art, executive style)

```
Color palette: ONLY tokens from Section 1.1 above
No: neon, rainbow gradients, high-saturation fills
Yes: subtle motion, clean geometry, data-driven forms
Animation: slow, deliberate — max 30fps, easing curves only
Background: always WHITE (#FFFFFF) or LIGHT_GRAY (#F3F4F6)
Typography: same scale as Section 1.2
```

---

## 3. Multi-Format Consistency Checklist

Before delivering ANY artifact, verify:

| Check | PDF | Web | XLSX | Chart |
|---|---|---|---|---|
| NAVY headers applied | ✓ | ✓ | ✓ | ✓ |
| ACCENT used only for emphasis | ✓ | ✓ | ✓ | ✓ |
| No rounded corners (except status chips) | ✓ | ✓ | N/A | ✓ |
| Light mode only | ✓ | ✓ | ✓ | ✓ |
| Table header: dark bg + white bold | ✓ | ✓ | ✓ | N/A |
| Status chips: ok/warn/risk/out | ✓ | ✓ | ✓ | N/A |
| Cover/header: full NAVY, no decoration | ✓ | ✓ | ✓ | N/A |
| Footer: confidential + page number | ✓ | N/A | N/A | N/A |
| Section label UPPERCASE + ACCENT color | ✓ | ✓ | ✓ | N/A |

---

## 4. Workflow (always follow this sequence)

```
STEP 1  Read relevant sub-skill SKILL.md (pdf / xlsx / frontend-design / algorithmic-art)
STEP 2  Extract/confirm design tokens from this file (Section 1)
STEP 3  Parse structured input (sprint plan, objectives, capacity data)
STEP 4  Build artifact using canonical components (Section 2A/B/C/D)
STEP 5  Run consistency checklist (Section 3)
STEP 6  Save to /mnt/user-data/outputs/
STEP 7  Call present_files
STEP 8  Offer to produce same content in other formats if relevant
```

---

## 5. Data Model (shared across all formats)

Every project should have these data fields available:

```typescript
interface ExecutivePlan {
  metadata: { title, horizon, version, date, owner }
  strategicObjectives: Objective[]   // max 3
  weeklyPriorities: Priority[]       // max 3 work + 2 personal
  sprints: Sprint[]                  // each with dailyAgenda[]
  capacity: { gross, buffer, net, byWorkstream }
  stressTest: { overloadPoints[], adjustments[], validation{} }
  outOfScope: OutItem[]
  deferredItems: DeferredItem[]
  reviewChecklists: { daily[], weekly[], triggers[] }
  immediateNextStep: string          // always exactly 1
}
```

---

## 6. Trigger Phrases Reference

| Phrase Pattern | Format Triggered |
|---|---|
| "make a PDF / playbook / deliverable for client" | PDF |
| "build a dashboard / cockpit / web version" | React/HTML |
| "create Excel / XLSX / spreadsheet" | XLSX |
| "visualize / chart / show graphically" | Algorithmic |
| "same design as before" | All: inherit tokens |
| "professional format / board-ready" | PDF or Web |
| "executive version of this" | PDF |
| "interactive version" | Web |
| "data version / reporting" | XLSX |

---

*Executive Artifact System v1.0 — Design-Consistent Multi-Format Production*
