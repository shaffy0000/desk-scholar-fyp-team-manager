# Desk Scholar (FYPilot) — FYP Team Budget & Project Manager

**Budget, build, and finish your Final Year Project together.**

> 🔒 Source code is private. This repository is a showcase of the project.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Riverpod](https://img.shields.io/badge/State-Riverpod-5A4FCF)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RLS-4169E1?logo=postgresql&logoColor=white)
![Material 3](https://img.shields.io/badge/UI-Material%203-757575)
![Tests](https://img.shields.io/badge/tests-103%20passing-brightgreen)

---

## Overview

Final Year Project teams in Pakistan usually fund hardware, software and printing out of their own pockets, and track
who paid what in WhatsApp chats and notebooks. **Desk Scholar** (codename *FYPilot*) is a mobile app that gives a
four-member FYP team one shared place for **money** (contributions, expenses, exact splits, balances, settlements) and
**work** (tasks, weighted milestones, effort logs, meetings, decisions, inventory) — with a full audit trail.

It is built with Flutter on top of a Supabase backend where **every rule that matters is enforced on the server**:
Row Level Security on every table, `SECURITY DEFINER` Postgres functions for login and financial actions, and integer
money arithmetic end-to-end.

## Key features

**Access without email or passwords**
- Sign in with **Project Code + Username + 4-digit PIN**; PINs are bcrypt-hashed and verified server-side
- Forced PIN change on first login, admin PIN reset, 5-attempt / 15-minute lockout, revocable device sessions
- Roles: Owner, Admin, Member, Viewer

**Money**
- **Contributions** with payment method (cash, bank transfer, JazzCash, Easypaisa…), proof upload, confirm / reject / reverse
- **Expenses** paid from the common fund or personally, split **equally, by percentage or custom amounts** — splits
  always sum exactly to the total (deterministic integer allocator, no floating point)
- Approval workflow; approved financial records are **reversed, never deleted**
- **Live dashboard**: total collected, common cash, pending items, per-member net positions (owes / is owed)
- **Settlements** between members, category breakdowns and analytics charts

**Work**
- **Tasks** with Kanban board, priorities, checklists, due dates and a review flow
  (To do → In progress → Ready for review → peer-verified)
- **Weighted milestones** that roll up into an overall project progress percentage
- **Effort tracking**: proof-of-work logs in 30-minute steps, peer verification, personal "My Effort" analytics,
  team "Fairness Radar" and streaks, and FYP-defence reports exported as **PDF / CSV**
- **Hardware & software inventory** (who holds which component, status, cost), **meetings** with attendees and action
  items, **decisions** log, comments with mentions

**Collaboration**
- **Realtime** updates across devices, in-app notifications, project-wide activity feed
- Light and dark themes (Material 3), accessible status chips (colour is never the only signal)

## Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/01_home_dashboard.png" width="230" alt="Home dashboard"/><br/><sub>Home: common fund & up next</sub></td>
    <td align="center"><img src="screenshots/02_money_balances.png" width="230" alt="Money"/><br/><sub>Money: member balances</sub></td>
    <td align="center"><img src="screenshots/03_tasks.png" width="230" alt="Tasks"/><br/><sub>Tasks & effort</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/04_weighted_milestones.png" width="230" alt="Milestones"/><br/><sub>Weighted milestones</sub></td>
    <td align="center"><img src="screenshots/05_my_effort.png" width="230" alt="My effort"/><br/><sub>My Effort analytics</sub></td>
    <td align="center"><img src="screenshots/06_analytics.png" width="230" alt="Analytics"/><br/><sub>Spending analytics</sub></td>
  </tr>
</table>

<sub>Screenshots are from the Flutter web build running against a local demo backend with sample data (no real team data).</sub>

## Tech stack

| Layer | Technology |
|---|---|
| App | Flutter (Material 3, light + dark), Android-first, iOS-compatible |
| State / navigation | Riverpod (`AsyncNotifier`, `FutureProvider`, streams), GoRouter with auth guards and a 5-tab `StatefulShellRoute` |
| Backend | Supabase — PostgreSQL, Row Level Security, `SECURITY DEFINER` RPCs, Realtime, private Storage buckets |
| Security | pgcrypto (bcrypt PIN hashes), anonymous-auth device sessions, flutter_secure_storage |
| Charts / export | fl_chart, pdf + printing |
| Quality | `flutter analyze` (strict casts / inference), 103 Flutter tests, pgTAP / SQL RLS test suites |

## Architecture

```
Flutter app (feature-first)                         Supabase
 ├── app/       router + guards, theme, env    ──▶  PostgREST (RLS on every table)
 ├── core/      Money value object + allocator      PostgreSQL + pgcrypto
 │              error mapping, shared widgets        SECURITY DEFINER RPCs
 └── features/  contributions, expenses,             (member_login, finance summaries,
                settlements, tasks, milestones,       approvals, reversals, effort stats)
                effort, hardware, software,          Realtime · private Storage
                meetings, decisions, activity …
```

- **Trust model** — the app signs in with an invisible anonymous Supabase session; real access requires an active
  member device session that only the server-side `member_login` function can create after verifying the PIN.
  Every RLS policy checks that membership.
- **Server-computed numbers** — balances, summaries and progress come from Postgres functions, so every device shows
  identical figures; the client never does money math with doubles.
- **Repositories + Riverpod** — widgets never call Supabase directly; repositories map errors to user-safe messages,
  and tests swap in fakes.
- Backend: 32 RLS-enabled tables, 77 table policies + 12 storage policies, 56 Postgres functions, 10 realtime tables —
  shipped entirely as SQL migrations.

## Status

✅ **MVP complete (phases 0–8).** All planned modules are built, the Supabase backend is deployed and verified,
`flutter analyze` is clean, the test suite passes and the Android build runs on device.
