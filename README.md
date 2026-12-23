# BusosPenedès

[![CI](https://github.com/polalco13/transport-penedes/actions/workflows/ci.yml/badge.svg)](https://github.com/polalco13/transport-penedes/actions/workflows/ci.yml)

Bus timetables between the Alt Penedès and Barcelona, built to be checked on a phone while you wait at the stop. Pick where you are and where you are going, and it shows the next three buses with a live countdown.

**Live:** [busos-alco.vercel.app](https://busos-alco.vercel.app) (the interface is in Catalan)

<p align="center">
  <img src="docs/screenshot.png" width="320" alt="Next buses from Sants to Vilafranca with a countdown for each one">
</p>

## What it does

- **Next three buses** for the chosen route, each with a countdown that changes colour as departure gets close.
- **The right timetable without thinking about it.** Weekdays, Saturdays, Sundays and holidays, plus the August weekday timetable, chosen from the date. A "holiday in Barcelona?" switch covers local holidays.
- **Full timetable** for any day of the week.
- **Nearest stop** from your location, so you don't have to pick the origin.
- **Swap** origin and destination with one tap for the way back.
- **Remembers your last search**, and every search has its own link (`?o=…&d=…&day=…`), so you can bookmark your usual trip.
- **No server.** All timetables ship with the app, so results are instant. Light and dark theme.

## How it works

- A Next.js app with every route prerendered as static content.
- Stops and routes live in [`busos/src/app/data/rutes.json`](busos/src/app/data/rutes.json) and timetables in [`busos/src/app/data/horaris.json`](busos/src/app/data/horaris.json): 8 routes between Sants, three stops on Avinguda Diagonal and Vilafranca bus station.
- All the schedule logic is in [`busos/src/lib/schedule/scheduleService.ts`](busos/src/lib/schedule/scheduleService.ts): picking the timetable for the date, the upcoming buses, the full day and the nearest stop. It is covered by tests with Node's built-in test runner.

## Stack

Next.js 14 · React · TypeScript · Tailwind CSS · shadcn/ui · Lucide

## Run it locally

The app lives in `busos/` and needs Node 24.

```bash
cd busos
npm install
npm run dev     # http://localhost:3000
npm test        # schedule logic
npm run build
```

## License

MIT, see [LICENSE](LICENSE).
