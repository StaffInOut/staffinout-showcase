# StaffInOut — workforce attendance without biometrics

<div align="center">
  <img src="assets/landing.png" alt="StaffInOut landing page" width="100%">
</div>

A production PDKS (personnel attendance tracking) platform for shift-based workplaces: retail, clinics, workshops, logistics. Employees check in without fingerprints, face scans or turnstiles — so there is no biometric data to store, leak or lose, and no hardware to install. A workplace is live in about five minutes: create a location, add employees, print or display the QR, done.

The source is **private** — it holds customer data. This repository is the product case study: what it does, how it is built, how it runs.

| | |
|---|---|
| **Web app** | `app.staffinout.com` — Nuxt 4, Vue 3, Nuxt UI, Tailwind 4 |
| **Mobile** | Expo SDK 58 / React Native 0.88 — live on Google Play, iOS in review |
| **API** | REST, organisation-scoped, documented endpoint by endpoint |
| **Data** | PostgreSQL + Drizzle ORM, Redis for sessions and caching |
| **Deploy** | Docker containers on a single VPS, no auto-deploy on `main` |

## The problem

Classic attendance systems assume the workplace has a fixed entrance, a power outlet and someone willing to touch a fingerprint reader forty times a day. Field teams, multiple branches, rotating shifts and seasonal staff break that assumption. Spreadsheets follow, and the payroll argument follows the spreadsheet.

StaffInOut replaces the hardware with something every employee already carries: a phone with a camera.

## What an employee does

Four login strategies, assigned per location group:

- **Dynamic QR** — a rotating code on a screen at the location, scanned in the app; cannot be photographed and reused later
- **Static QR** — a printed code for sites without power or connectivity
- **PIN** — for shared devices and kiosk tablets
- **Web form** — for employees without a smartphone

Check-in, check-out and overtime are recorded with location, timestamp and method. The app also serves as shift calendar, leave balance tracker and route checklist for field staff.

## What a manager gets

- Live activity feed — who checked in where, right now
- Timesheets with overtime and break deductions, exportable to payroll (XLSX)
- Route compliance for field teams: planned stops vs. visited stops with timestamps
- Leave balances and requests, per employee and per organisation
- Multi-organisation and multi-language (TR/EN) from the first screen

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    WEB["Web app<br/>Nuxt 4 + Vue 3"]
    MOB["Mobile app<br/>Expo · iOS & Android"]
    KIOSK["Kiosk / printed QR<br/>static code"]
  end

  subgraph Server["Single VPS · Docker"]
    API["Nuxt server routes (h3)<br/>REST API + session auth"]
    REDIS[("Redis<br/>sessions · cache")]
    MAIL["Resend<br/>transactional mail"]
  end

  DB[("PostgreSQL 16<br/>Drizzle ORM · UTC")]

  WEB --> API
  MOB --> API
  KIOSK -. scanned by .-> MOB
  API --> DB
  API --> REDIS
  API --> MAIL
```

## Design decisions worth naming

**UTC in the database, local time in the response.** Every timestamp is stored in UTC. Organisation-scoped API responses return ISO strings with the organisation's configured offset. Incoming datetime filters are read as UTC and never re-shifted server-side — filtering stays deterministic while the UI stays local. This one policy removed an entire class of "the shift looked like it started yesterday" bugs.

**Organisation isolation at the query layer.** A single database serves every tenant; every query is scoped by organisation at the repository boundary, not by a filter the caller remembers to add.

**No biometric data, ever.** The product never asks for a fingerprint, a face or an ID scan. Attendance is an event with a method, a location and a time — not a person's body.

**Boring deployment on purpose.** One VPS, two containers (app + database), backups off the box. A two-person team can hold the whole system in its head at 02:00 when something breaks.

## Documentation

The platform is specified in a 118-page documentation set — account and organisation setup, locations and login strategies, employees, shifts, routes, timesheets, leave, activity log, the full REST API reference, deployment and environment variables.

## Screens

<div align="center">
  <img src="assets/app.png" alt="StaffInOut web application" width="100%">
</div>

---

**Live:** [staffinout.com](https://staffinout.com) · [app.staffinout.com](https://app.staffinout.com) — BS Digital Teknoloji A.Ş., İstanbul
