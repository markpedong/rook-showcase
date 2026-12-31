<div align="center">

# Rook

**Personal finance, built for everyday life.**

A native, local-first iOS finance application.

![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0D96F6?style=flat-square&logo=swift&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=black)

</div>

---

## Overview

Rook is an iOS personal finance project focused on making day-to-day financial management responsive, reliable, and approachable — even without an internet connection.

## Core capabilities

- Wallet and transaction management
- Credit card balances, payments, and installment plans
- Investment tracking and transaction history
- Local-first data entry, editing, and deletion
- Background synchronization and reconciliation
- Reusable native SwiftUI interfaces

## Architecture

The application prioritizes local persistence for a responsive user experience, then reconciles changes asynchronously with the backend.

~~~mermaid
flowchart LR
    UI[SwiftUI interface] --> Domain[Finance domain]
    Domain --> Local[(SQLite)]
    Local --> Queue[Durable sync operations]
    Queue --> Sync[Reconciliation]
    Sync <--> Cloud[(Supabase / PostgreSQL)]
    Local --> UI
~~~

### Engineering focus

| Area | Approach |
| --- | --- |
| Offline-first UX | Read from local data and commit changes before network synchronization. |
| Financial consistency | Keep balance calculations and queued operations aligned. |
| Synchronization | Design for durable replay, conflict handling, and duplicate prevention. |
| Native experience | Use a consistent SwiftUI component system. |

## Status

Active personal engineering project. This repository is a public product and architecture showcase; the application source code and financial data are not included.

---

<div align="center">
<sub>Built by <a href="https://github.com/markpedong">Mark Pedong</a>.</sub>
</div>
