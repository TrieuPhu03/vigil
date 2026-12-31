# Vigil | Design system

**Approved direction — Concept 03.** This is the implementation guide for `apps/web`. It supersedes the earlier visual concepts. The application is still in planning.

Use [Skymetrics by Zajno](https://dribbble.com/shots/27460154-Dashboard-Design-for-a-Shopify-Intelligence-Platform) for the overall layout, navigation and visual hierarchy (70%). Retain Concept 02's compact tables, thin chart lines and segmented availability history (30%). These proportions describe influence, not column widths.

## Overview

An operator should see the current service state, the age of the last observation and any open incident before interpreting historical trends.

```text
Sidebar          Overview                       Last 24 hours    Demo checkout
                 Service operational                    Last check · 10:25 UTC
Overview         ┌───────────┬──────────────┬──────────────┬───────────────┐
Check history    │ Uptime    │ Avg. latency │ Incidents    │ Coverage      │
Incidents        └───────────┴──────────────┴──────────────┴───────────────┘
                 ┌────────────────────────────────┐ ┌──────────────────────┐
                 │ Response time   Average | Peak │ │ Availability         │
                 │ Latency over time              │ │ Selectable intervals │
                 └────────────────────────────────┘ └──────────────────────┘
                 ┌────────────────────────────────┐ ┌──────────────────────┐
Theme            │ Recent checks                  │ │ Recent incidents     │
Operator         └────────────────────────────────┘ └──────────────────────┘
                 Simulated monitoring data             Every 5 minutes · UTC
```

- Use a neutral canvas and flat, opaque panels. Separate panels with narrow gutters. Reserve fine rules for rows and sections within a panel. Avoid heavy shadows, gradients and decorative charts.
- Use a compact monochrome signal mark with the Vigil wordmark. Show active navigation with a neutral fill, heavier text and `aria-current="page"`.
- Keep the time range and monitor label at top right. Present the single demo monitor as a label. Enable a selector only when multiple monitors exist.
- For downtime, promote the affected monitor, start time and a link to the incident above the KPI row. Preserve the selected time range when opening details. Current state always reflects the latest probe.
- The public status page uses the same typography, palette and chart conventions in a single column. Lead with current state and incident information. Omit operator navigation, account details and mutation controls.

## Tokens

Use CSS custom properties in `apps/web/src/app/globals.css` and map them to Tailwind and shadcn/ui tokens. Light is the initial theme. The theme switch changes all surfaces, axes, menus and tooltips together. Persist the user's preference locally.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--background` | #F3F4F3 | #151615 | Canvas |
| `--card` | #FFFFFF | #242524 | Sidebar, panels and popovers |
| `--foreground` | #191B1A | #F5F6F4 | Headings, values and primary text |
| `--muted-foreground` | #646966 | #B3B8B4 | Labels, axes and captions |
| `--border` | #EBEDEB | #373A37 | Decorative dividers |
| `--accent` | #F3F5F3 | #303330 | Hover and active navigation |
| `--success` | #187142 | #81DBA1 | Healthy text and focus outline |
| `--success-surface` | #E3F5E8 | #223E2E | Positive badge |
| `--signal` | #39AA70 | #65CE91 | Chart accent |
| `--critical` | #B23041 | #FF9BA7 | Down state and error text |
| `--critical-surface` | #FFE9EC | #46292E | Critical badge |

Use Inter with system sans-serif fallbacks and tabular numerals. Use the same font for metrics and labels. Reserve monospace for code, raw identifiers and technical payloads.

| Element | Size / weight | Geometry |
|---|---|---|
| Page title | 24 px / 600 | 1.25 line height, 21 px on small screens |
| Metric value | 25 px / 550 | 22 px on small screens, units at 15 px |
| Panel heading | 14 px / 600 | Sentence case |
| Body | 13 px / 400 | 1.45 line height |
| Table and controls | 12 px / 400–500 | 8 px vertical cell padding, right-align numbers |
| Captions and badges | 11–12 px / 400–500 | Increase size when needed for legibility |

Use 13 px panel corners, 16 px panel padding, 14 px KPI padding and 10 px grid gaps. Use 7–8 px control corners, 4 px badge corners and 16 px Lucide icons. The prototype's outer rounded frame belongs to the preview. The deployed app fills the viewport.

## Responsive layout

Apply these thresholds to the available dashboard width, including the navigation.

| Width | Navigation | Content |
|---|---|---|
| Above 880 px | 164 px sidebar, collapsible to 48 px | Four KPIs. Both content rows use 1.52fr / 1fr |
| 681–880 px | Horizontal navigation with text | Four KPIs and paired panels |
| 486–680 px | Compact horizontal navigation | Two KPI columns. Stack the remaining panels |
| Up to 485 px | Wrapping header, labeled navigation and icon theme switch | Controls below title, two KPI columns, 12 px panel padding |

Give icon-only controls accessible names. Keep the selected monitor, service state and timestamp visible on mobile. Move secondary table fields into expandable details if needed. Avoid page-wide horizontal scrolling.

## Data and interaction

Follow the [API contract](API.md) and [incident rules](ARCHITECTURE.md). Use one shared time window across metrics, charts, checks and incidents. Default to 24 hours and offer 12 and 6 hours. Use UTC consistently and include the date when crossing midnight. Keep the simulated-data label visible for the demo.

| Component | Behavior |
|---|---|
| Uptime | Up divided by up plus down. Show two decimal places. Show “No data” with zero valid checks. |
| Average latency | Arithmetic mean of measured response times for up and down samples. Exclude checker errors and nulls. Show whole milliseconds. |
| Incidents | Count incidents opened in the window using complete history. Always surface an ongoing incident, even if it started earlier. |
| Coverage | Valid checks divided by expected five-minute slots. Show the fraction alongside the percentage. Expect 288, 144 or 72 slots. |
| Response time | Average and Peak toggle. Use 24 equal time buckets. Plot the selected period with a thin green line and the previous period with a dashed neutral line when available. Leave empty intervals blank. |
| Availability | Use 48 segments for 24h and 12h, 36 for 6h. Group by scheduled time. A failed check marks an interrupted interval. Distinguish missing data with a gap or hatch. Show successful, failed and missing/error counts on selection. |
| Check history | Show five newest checks on Overview. View all opens the selected window with All and Failed filters, newest first, 12 rows per page. Keep checker errors distinct from confirmed downtime. |
| Incidents | Show recent incidents with start, end, duration and explicit status. Expand inline for details. View all uses API cursor pagination. |

### MVP data boundaries

- `GET /api/status` supplies 24 hours of samples. Filter by timestamps and preserve missing slots. Derive previous-period comparisons for 6h or 12h only when the preceding window is available. Hide the comparison line, legend and deltas for 24h until 48h of history is available.
- The sample contract omits HTTP codes. Omit the prototype's HTTP column and specific 503 claims until the API exposes them. Never infer an HTTP status from a failed check.
- The public incident list is capped at five. Use operator history to obtain a complete count or label the list “Recent incidents” and omit the total. Never count a partial page as the full period.
- Show percentages for rates and percentage points for changes in uptime. Higher uptime and lower latency are favorable. Always pair color with a label or direction. Show “All resolved” only when confirmed.

## States and accessibility

- Follow the API's current state. Use “Operational”, “Down”, “Unknown”, “Stale” and “Paused”. An unknown or stale observation can coexist with an open incident. Never imply recovery when data stops arriving.
- During initial loading, reserve the panel geometry. For an empty window show “No checks in this period”. On refresh failure retain the last known data with its timestamp and a visible retry action. Distinguish fetch errors from monitored outages.
- Use keyboard-operable filters, disclosures and navigation. Provide a visible focus indicator. Chart values must be available by keyboard and touch. Use one focusable timeline with arrow-key selection and announce selected intervals. Provide a text or table equivalent for charts.
- Check normal text contrast at 4.5:1 and essential non-text controls at 3:1. Use the darker success token where the signal accent alone lacks contrast. Support reduced motion and touch targets around 44 px. Preserve focus on refresh.

## Implementation and review

Build in [apps/web](STRUCTURE.md) with Tailwind CSS, shadcn/ui primitives and shadcn/ui Charts with Recharts. Keep presentation close to the consuming feature. Reuse visual primitives in `src/components/ui` and charts in `src/components/charts`. Use [Better Auth](AUTH.md) for operator identity.

Before accepting a screen, check both themes at 360, 768 and 1280 px. Exercise sidebar collapse, range changes, chart selection, failed-check filters and incident expansion. Test no samples, incomplete coverage, an active outage, recovery and stale data. Verify that the public static export contains no operator-only information.
