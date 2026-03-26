# Portfolio Case Study: Friday Musical Show — Usher App

<p align="center">
  <img src="assets/ticket_validation.png" width="280" alt="Ticket Validation" />
</p>

---

## Overview

**Role**: Senior Flutter Developer
**Timeline**: Iterative development alongside backend API evolution
**Platform**: iOS & Android
**Stack**: Flutter · Clean Architecture · Riverpod · Dio · GoRouter · Material 3

---

## The Problem

The Friday Musical Show is a live theater production that seats hundreds of guests per performance. Entry management was the bottleneck: ushers needed to validate QR-coded tickets, verify seat assignments, and check in guests — all within a compressed 30-minute pre-curtain window.

The constraints were unforgiving:

- **Speed**: Each scan-to-decision cycle had to complete in under 2 seconds. A 5-second delay per guest, multiplied across hundreds of arrivals, means a delayed curtain.
- **Accuracy**: A false "invalid" read turns away a paying customer. A missed duplicate entry creates a double-booking confrontation at the seat.
- **Reliability**: Theater lobbies have inconsistent lighting, noisy environments, and ushers holding phones one-handed. The app had to work under pressure, not just in a demo.
- **Evolving Backend**: The API was being built in parallel. The mobile app needed to ship features against endpoints that didn't exist yet, then adapt as the real response shapes arrived.

---

## The Solution

A purpose-built staff tool designed around one interaction loop: **Scan → Decide → Act → Next guest.**

### Core Interaction Design

The app reduces every decision to a single bottom sheet with three possible states:

| State | Visual Signal | Action Available |
|-------|--------------|-----------------|
| **Valid Ticket** | Green banner | "Check In" (one tap) |
| **Already Entered** | Gold warning banner | "Undo Check-In" (reversal) |
| **Invalid Ticket** | Red banner | Dismiss only |

The usher never navigates away from the scanner. Scan → sheet appears → act → sheet dismisses → scan again. The camera stays live underneath.

<table>
  <tr>
    <td align="center"><strong>Valid Ticket → Check In</strong></td>
    <td align="center"><strong>Invalid QR → Reject</strong></td>
  </tr>
  <tr>
    <td><img src="assets/ticket_validation.png" width="240" /></td>
    <td><img src="assets/invalid_ticket.png" width="240" /></td>
  </tr>
</table>

> **UX Decision**: The seat number (B5) is the largest typographic element on the sheet — ushers glance at it from arm's length while directing guests down the aisle.

### Sensory Feedback Layer

The phone vibrates the instant a QR code is detected — before the API call even starts. This gives the usher immediate tactile confirmation that the scan registered, decoupling perceived responsiveness from network latency. The implementation uses both `HapticFeedback` (system-level) and the `vibration` plugin (with device amplitude capability checks) for cross-platform reliability.

---

## Technical Architecture

### Clean Architecture with Riverpod

The codebase follows a strict three-layer separation:

**Presentation** → watches Riverpod providers, renders UI, handles user interaction
**Domain** → defines entities, repository contracts, and business logic via providers
**Data** → implements repositories, handles JSON serialization, manages API communication

This separation paid dividends when the backend response shape changed mid-development. The show slot check-in endpoint initially returned a flat list, then shipped as a nested structure (`bookings → seats → checked_in_seats`). The fix was isolated entirely to the datasource layer — a single file change. No entity, provider, or UI code was touched.

### State Management: Why Riverpod

Riverpod was chosen over BLoC for three reasons:

1. **No BuildContext dependency** — providers can be read from anywhere, including interceptors and utility functions.
2. **Built-in caching** — `FutureProvider.family` caches booking lookups by ID. Scanning the same ticket twice doesn't hit the network twice.
3. **Granular invalidation** — after a check-in mutation, only the affected providers are invalidated. The show detail cache stays warm.

Authentication state is managed through a `StateNotifier<AuthState>` with explicit lifecycle states (`loading`, `authenticated`, `error`, `unauthenticated`). GoRouter listens to auth state changes via a `refreshListenable` notifier and automatically redirects between login and home screens.

### Persistent Authentication

JWT tokens are stored in OS-level encrypted storage (`flutter_secure_storage`). On app launch, the auth provider calls `GET /auth/me` with the stored token. If valid, the user lands on the home screen without re-entering credentials. If expired, they're redirected to login. This happens before the first frame renders.

A Dio interceptor transparently attaches the JWT to every outbound request — no manual header management anywhere in the codebase.

### Defensive Data Parsing

The data layer was designed to survive API inconsistency:

- Models accept both `snake_case` and `camelCase` field names
- Nullable fields with sensible defaults prevent cast exceptions on unexpected `null` values
- The show slot check-in datasource handles seats as either strings (`"A5"`) or objects (`{"id": "A5", "row": "A"}`) and `checked_in_seats` as either string arrays or object arrays with timestamps

This defensiveness was not theoretical — every one of these cases was encountered in production API responses.

### Observability

Every API request and response is logged to the debug console with ANSI color coding: cyan for outbound requests, green for successful responses, red for errors. A `ProviderObserver` tracks all Riverpod state transitions. During development, this made it possible to diagnose issues like "why does the ticket show invalid?" by reading the console log without attaching a debugger.

---

### Real-Time Seat Occupancy

The check-in dashboard gives ushers and stage managers a live view of seat occupancy per show slot — split into Checked In and Pending tabs with summary counts.

<table>
  <tr>
    <td align="center"><strong>Checked In</strong></td>
    <td align="center"><strong>Pending Seats</strong></td>
    <td align="center"><strong>All Events</strong></td>
  </tr>
  <tr>
    <td><img src="assets/checkin_dashboard.png" width="220" /></td>
    <td><img src="assets/pending_seats.png" width="220" /></td>
    <td><img src="assets/all_events.png" width="220" /></td>
  </tr>
</table>

---

## Technical Wins

### 1. Clean Architecture Under Real Constraints

This wasn't an academic exercise in layer separation. The backend was shipping endpoints in parallel with mobile development. Repository interfaces were defined from the OpenAPI spec before the endpoints were live, allowing feature development to proceed against the contracts. When real responses arrived with different shapes, the adaptation was contained to the data layer.

### 2. Staff-Centric UX

Every design decision was filtered through one question: "Does this make the usher faster?" The enlarged seat number typography on the ticket sheet exists because ushers glance at it from arm's length while directing guests. The flash toggle exists because theater lobbies have inconsistent lighting. The haptic feedback exists because ushers can't always look at the screen while managing a queue.

### 3. Robust Error Handling Without UX Degradation

Technical errors are mapped to human-readable messages at the provider level. A `DioException` with status 401 becomes "Invalid email or password." A timeout becomes "Connection timed out. Please check your internet." The user never sees a stack trace or a raw exception type. But the developer console shows the full technical detail in color-coded logs.

### 4. Zero-Navigation Check-In Loop

The scanner screen is the only screen the usher needs during active entry. The bottom sheet appears over the scanner, displays the verdict, accepts the action, and dismisses — all without a route change. The camera stays mounted underneath. This eliminates the camera restart latency that would occur with a navigate-away-and-back pattern.

### 5. Adaptive Build Pipeline

Build scripts auto-increment version numbers with platform-mode labels (`1.0.0+12-apk-release`, `1.0.0+13-ipa-debug`), providing traceability for every artifact. The arm64-only release APK is 25MB — half the size of a fat APK — because the script targets only the architecture that covers 95% of modern Android devices.

---

## Metrics

| Metric | Value |
|--------|-------|
| Scan-to-sheet latency | < 2 seconds (network-dependent) |
| Release APK size (arm64) | ~25 MB |
| Dart files | 41 |
| Architecture layers | 3 + Core |
| API endpoints consumed | 10 |
| Bottom sheet states | 3 (valid, entered, invalid) |
| Build script variants | 7 (release/debug/profile × platform) |

---

## Technology Summary

```
Flutter · Dart · Riverpod · GoRouter · Dio · Material 3
Clean Architecture · mobile_scanner · flutter_secure_storage
vibration · Google Fonts (Playfair Display) · flutter_svg
```

---

*Built for the lobby. Designed for pressure. Engineered for reliability.*
