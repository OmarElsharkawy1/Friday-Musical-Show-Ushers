# Friday Musical Show — Usher App

> A staff-facing mobile application engineered for high-pressure theater entry management. Built with Flutter, Clean Architecture, and a relentless focus on speed-of-interaction for front-of-house ushers.

<p align="center">
  <code>Flutter</code> · <code>Riverpod</code> · <code>Clean Architecture</code> · <code>Dio</code> · <code>GoRouter</code> · <code>Material 3</code>
</p>

> **Note:** Source code is proprietary and not included in this repository. This repo showcases the project through screenshots, architecture documentation, and a detailed case study.

---

## App Preview

<table>
  <tr>
    <td align="center"><strong>Login</strong></td>
    <td align="center"><strong>Home Screen</strong></td>
    <td align="center"><strong>Ticket Validation</strong></td>
  </tr>
  <tr>
    <td><img src="assets/login-screen.jpeg" width="220" /></td>
    <td><img src="assets/home-screen.jpeg" width="220" /></td>
    <td><img src="assets/valid-ticket.jpeg" width="220" /></td>
  </tr>
  <tr>
    <td align="center"><strong>Invalid Ticket</strong></td>
    <td align="center"><strong>Checked In</strong></td>
    <td align="center"><strong>Pending Seats</strong></td>
  </tr>
  <tr>
    <td><img src="assets/invalid-ticket.jpeg" width="220" /></td>
    <td><img src="assets/show-checkedin-tab.jpeg" width="220" /></td>
    <td><img src="assets/show-pending-tab.jpeg" width="220" /></td>
  </tr>
  <tr>
    <td align="center"><strong>All Events</strong></td>
    <td align="center"><strong>Filter by Date</strong></td>
    <td align="center"><strong>Show Times</strong></td>
  </tr>
  <tr>
    <td><img src="assets/all-shows-screen.jpeg" width="220" /></td>
    <td><img src="assets/filter-shows-by-date.jpeg" width="220" /></td>
    <td><img src="assets/show-times-bottomsheet.jpeg" width="220" /></td>
  </tr>
</table>

---

## The Problem

Live theater entry is a high-stakes, time-constrained operation. Hundreds of guests arrive within a 30-minute window, each holding a QR-coded ticket. The usher must validate, check in, and seat guests before curtain — with zero tolerance for errors or delays. A slow app, a false "invalid" read, or a missed duplicate entry can cascade into a chaotic lobby and a delayed show.

## The Solution

A purpose-built mobile tool that reduces the scan-to-decision cycle to under 2 seconds. One scan. Instant haptic confirmation. Clear visual verdict. Check in or flag — then move to the next guest.

---

## Features

| Feature | Description |
|---------|-------------|
| **QR Ticket Scanner** | Camera-based scanning with flash toggle and haptic feedback on detection |
| **3-State Ticket Sheet** | Valid (green) → Check In, Already Entered (gold) → Undo, Invalid (red) → Reject |
| **Real-Time Check-In** | One-tap check-in with server confirmation and instant state transition |
| **Undo Check-In** | Reverse an accidental check-in without leaving the ticket view |
| **Today's Show** | Auto-surfaces the current or next show with live occupancy stats |
| **All Events** | Browse, search by name, filter by date, drill into any show slot |
| **Seat Occupancy** | Two-tab view: Checked In vs. Pending seats per show time |
| **Persistent Auth** | JWT stored in OS-level secure storage; session survives app restarts |

---

## Architecture

### Clean Architecture — Three Layers + Core

```
┌─────────────────────────────────────────────────────┐
│                  PRESENTATION                        │
│  Screens · Widgets · GoRouter · UI State             │
├─────────────────────────────────────────────────────┤
│                    DOMAIN                            │
│  Entities · Repository Contracts · Riverpod Providers│
├─────────────────────────────────────────────────────┤
│                     DATA                             │
│  Models · Remote Datasources · Repository Impls      │
├─────────────────────────────────────────────────────┤
│                     CORE                             │
│  Dio Client · Secure Storage · Theme · Router · Utils│
└─────────────────────────────────────────────────────┘
```

**Dependency rule**: each layer only depends on the layer directly below it. Presentation watches Riverpod providers (Domain). Providers call repository interfaces (Domain). Implementations live in Data. Core is shared infrastructure.

### Key Architectural Decisions

| Decision | Rationale |
|----------|-----------|
| **Riverpod** over BLoC/Provider | Compile-time safety, no `BuildContext` dependency, built-in caching with `FutureProvider.family` |
| **GoRouter** with auth guards | Declarative routing, automatic redirect on auth state changes via `refreshListenable` |
| **Dio Interceptors** | Centralized JWT injection, ANSI-colored request/response logging for debugging |
| **Model → Entity separation** | API contract changes never leak into business logic; domain stays pure |

### Scan → Check-In Flow

```
Scan QR → Parse URL → Vibrate → Fetch Booking + Show + Status
    │
    ├── Valid + Not Checked In  →  "Check In" (one tap)
    ├── Valid + Already Entered →  "Undo Check-In" (reversal)
    └── Invalid / Bad QR       →  Red "Invalid Ticket" banner
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Flutter 3.32+ |
| Architecture | Clean Architecture |
| State Management | Riverpod |
| Networking | Dio |
| Routing | GoRouter |
| QR Scanning | mobile_scanner |
| Storage | flutter_secure_storage |
| Haptics | vibration |
| UI | Material 3 + Playfair Display |

---

## Error Handling

- **User-facing**: Friendly messages mapped from HTTP status codes and Dio exceptions
- **Developer-facing**: ANSI-colored console logging (cyan → request, green → response, red → error)
- **Architecture**: Errors caught at provider/notifier level, propagated as typed state
- **UI**: SnackBars for transient errors, inline error states for screen-level failures

---

## Metrics

| Metric | Value |
|--------|-------|
| Scan-to-sheet latency | < 2 seconds |
| Release APK size (arm64) | ~25 MB |
| Architecture layers | 3 + Core |
| Bottom sheet states | 3 (valid, entered, invalid) |

---

## Case Study

See [CASE_STUDY.md](CASE_STUDY.md) for a deep dive into the problem, solution, architectural decisions, and technical wins.

---

## License

Proprietary. All rights reserved. Source code is not included in this repository.
