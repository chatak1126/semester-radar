# Semester Radar

Semester Radar is a personal academic workload planner for tracking subjects, assignments, deadlines, study hours, and semester progress. It is a fully client-side static website built with HTML, CSS, and vanilla JavaScript.

## The problem

Students balance work across several subjects and often lose sight of overlapping due dates or where their study time is going. Semester Radar brings upcoming work, daily task lists, workload pressure, and progress into one practical view.

## Features

- Dashboard with live task counts, today's tasks, upcoming deadlines, weekly workload, and capacity pressure.
- Subject management with progress, colors, duplicate-name checks, and safe delete choices for associated tasks.
- Task creation, editing, completion, reopening, deletion, detail view, search, filters, and sorting.
- Monthly and weekly calendar views with date selection and per-day workload.
- Analytics derived from actual task and subject data.
- Personal settings, study capacity, theme selection, JSON import/export, and clear-data controls.
- In-app deadline and heavy-workload notifications.
- Optional demo data and dismissible onboarding.
- Responsive layouts for desktop, tablet, and mobile.

## Technologies

- HTML5
- CSS3 (Grid, Flexbox, custom properties, responsive media queries)
- Vanilla JavaScript (ES6+)
- Browser localStorage and File APIs

No build tools, framework, backend, or third-party runtime package is required. Google Fonts are an optional external typography resource; system sans-serif fallbacks are included.

## Project structure

```text
semester-radar/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── app.js
└── README.md
```

## Run locally

Open `index.html` in a modern browser, or serve this folder with any static HTTP server. For example, Python's built-in server can be run from the project directory:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Data and privacy

Application data is stored in the browser's localStorage under the `semesterRadar.v1` key. Data remains on that browser profile and does not synchronize across devices. Export a JSON backup before clearing browser storage or moving devices. Import validates the supported schema before offering to replace current app data.

## Screenshots

Add screenshots here, for example:

```text
![Dashboard](screenshots/dashboard.png)
![Calendar](screenshots/calendar.png)
```

## Known limitations

- There is no account, cloud backup, or cross-device synchronization.
- Notifications are in-app only; browser push notifications are not used.
- Calendar task placement uses due dates. Tasks without due dates are omitted from daily workload calculations.
- The current interface is a single-page client-side application; data migration beyond schema version 1 is not included.

## Future improvements

- Add recurring study sessions and a weekly planner independent of due dates.
- Add richer export formats and explicit merge workflows.
- Add optional browser notifications and calendar file export.
- Add automated accessibility and browser interaction coverage.

## Deploy with GitHub Pages

1. Commit the project files to a GitHub repository.
2. In repository **Settings → Pages**, select **Deploy from a branch**.
3. Choose the branch and project root folder, then save.
4. Open the published Pages URL after GitHub finishes deployment.

Because the app uses relative paths and has no build step, the repository root can be published directly.
