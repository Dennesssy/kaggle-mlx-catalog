# Car Dashboard Replica

Static replicas built from `car-service-dashboard.dva` → `datasets/embedded2/data.csv`.

## What's inside

- `index.html` – lightweight hero + KPI + 12-row service table (original quick mock).
- `dashboard-data.json` – aggregated dataset powering every chart (counts, revenue, CSAT, pending timelines, etc.).
- `dashboard.html` – full Oracle DV–style dashboard with Plotly charts bound to `dashboard-data.json`, plus size/feature states driven by the JSON `uiStates`.
- `full-data.csv` – extracted Mahindra service dataset (87,613 rows, read-only).

## Verifying / running

1. Run a lightweight static server (prevents browser `file://` CORS issues), e.g.:
   ```bash
   cd /Users/denn/Kaggle/OCIAIANAlYTICS/car-dashboard-replica
   python3 -m http.server 9000
   ```
   then visit `http://localhost:9000/dashboard.html`.
   The page fetches `dashboard-data.json`, so both files must stay in the same directory.
2. For the simple table view, open `index.html` directly (no fetch requests there).

### Dashboard controls

- State switcher (Small/Medium/Wide/Tall) morphs cards with smooth transitions and toggles features (filters, accordion timeline, location search) based on `dashboard-data.json` → `uiStates`.
- Work-type filter studio (enabled in Medium/Wide states) lets you include/exclude work types for the pending timeline; Reset returns to “all types.”
- Location search (enabled where allowed by the state) filters the service cards inline.

### Data highlights

- 33,581 invoices · 87,613 service lines · 5,568 unique cars (April 2024 Chennai network).
- 24 pending invoices, average invoice total ₹5,518.88, average CSAT 8.76/10.
