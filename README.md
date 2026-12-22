# Work Schedule Planner (Gestión de Jornada)

> Personal scheduling, time tracking and PDF reporting · MVP

A calendar-based prototype for planning shifts, worked weekends, compensatory time, holidays, leave and overtime.

## Scope

A static single-file `index.html` application with configurable calendar rules and `localStorage` persistence. There are no accounts, server-side storage or cross-device synchronization. It is not an official time-clock system or a legally validated labor calculator.

## Run locally

Requires Python 3 to serve static files; no npm dependencies or backend.

```bash
git clone https://github.com/albertomx2/Gestion-Jornada.git
cd Gestion-Jornada
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://localhost:8000. Stop with Ctrl+C. Any static server can also be used. Tailwind and html2pdf are loaded from CDNs and require Internet access.

## Workflow

1. Review work-hour settings and weekend patterns.
2. Select a month and open a day to enter hours or exceptions.
3. Inspect counters and compensatory time.
4. Export a PDF when a visual report is needed.

Data belongs to the browser and origin. Changing ports, using private browsing or clearing storage may hide or remove records. PDF output is a report, not a restorable backup.

## Verification and limitations

No automated test suite is included. Check known examples against the hour totals and compensation calculations before relying on them. Rules represent this prototype, not every labor agreement or calendar.

Do not publish employee data or use this as a company time record without validating rules, privacy, restorable exports and backups. Documentation does not change application behavior.
