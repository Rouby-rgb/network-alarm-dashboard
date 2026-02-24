# Network Alarm Dashboard

A single-file, zero-dependency HTML dashboard for visualising and analysing network alarm exports. Drop in a CSV and get an instant, interactive NOC-grade view of your alarm data.

---

## Features

### Upload
- Drag-and-drop or click-to-browse CSV upload
- Parsed in-browser with [PapaParse](https://www.papaparse.com/) — no data leaves your machine

### Header
- Sticky NOC branding bar with live clock (updates every second)
- Loaded filename displayed; "Load new file" resets the dashboard

### Health Banner
- Full-width status banner — **Critical** (red), **Major** (orange), or **Stable** (green)
- Pulsing indicator dot + data date range

### KPI Cards
- One card per severity: **Critical · Major · Minor · Warning · Info**
- Animated count-up on load, percentage of total shown beneath each

### Charts
| Chart | Type | Description |
|---|---|---|
| Alarm Type Distribution | Doughnut | Breakdown by `Alarm Type` column — click any slice for a description and severity split |
| Acknowledged vs Unacknowledged | Doughnut | Green/red split by `Acknowledged` column |
| Top 20 Sites | Horizontal Bar | Sites ranked by alarm count, bars coloured by dominant severity |

### Critical Sites Panel
- Grid of tiles, one per site with at least one Critical alarm
- Shows critical alarm count + proportional bar
- **Click any tile** to open a drill-down modal for that site

### Site Drill-Down Modal
Full alarm table for the selected site with live filters:

| Filter | Type |
|---|---|
| Search | Text — matches Object Name & Alarm Name |
| Severity | Dropdown — defaults to Critical |
| Alarm Type | Live text filter |
| Acknowledged | Dropdown — All / Ack'd / Unack'd |
| First Detected | Date range (From → To) |
| Occurrences | Numeric Min – Max range |

Active filters glow blue. **✕ Clear** resets all filters in one click.

### Alarm Table
- Filterable by severity using quick-filter buttons
- Column-level filters on every column:
  - Severity dropdown, Site Name text, Alarm Name text, Alarm Type text
  - First Detected date range, Acknowledged dropdown, Occurrences min/max
- Sorted by First Time Detected (newest first) by default
- Paginated — 25 rows per page

---

## CSV Format

The dashboard expects a CSV with the following exact column headers:

```
Last Time Detected, Site Name, Object Name, Alarm Name, Object Type,
Probable Cause, Severity, OLC State, Additional Text, Alarm Type,
Site ID, Object ID, Urgency, Acknowledged, Acknowledged By,
First Time Detected, Number Of Occurrences
```

**Severity values:** `Critical` · `Major` · `Minor` · `Warning` · `Info`
**Acknowledged values:** `true` · `false`

---

## Usage

No build step, no install, no server required.

```bash
# Clone the repo
git clone https://github.com/Rouby-rgb/network-alarm-dashboard.git
cd network-alarm-dashboard

# Open directly in your browser
open network-dashboard.html
```

Or just download `network-dashboard.html` and open it in any modern browser.

---

## Libraries (CDN)

All loaded from CDN — no local dependencies.

| Library | Version | Purpose |
|---|---|---|
| [PapaParse](https://www.papaparse.com/) | 5.4.1 | CSV parsing |
| [Chart.js](https://www.chartjs.org/) | 4.4.1 | Charts |
| [IBM Plex Sans + Mono](https://fonts.google.com/specimen/IBM+Plex+Sans) | — | Typography |

---

## Design

Dark professional theme built for NOC environments.

| Token | Value |
|---|---|
| Background | `#0d1117` |
| Surface | `#161b22` |
| Critical | `#ff4d4f` |
| Major | `#ff8c00` |
| Minor | `#ffd700` |
| Warning | `#58a6ff` |
| Info | `#3fb950` |

---

## License

MIT
