# Bolbat Auto

> **Showcase repository** — documentation only. Source code is not published due to project confidentiality.

---

# Project Overview

Production web platform for searching vehicles from US insurance auctions. Aggregates auction inventory from external API sources and provides a multi-user search and browsing interface for auction vehicle data.

**Scale:** hundreds of thousands of auction listings

---

## Business Problem

Working with US insurance auction inventory required navigating multiple external data sources manually. Users needed a dedicated production platform to search, filter and browse available vehicles from insurance auctions through a single interface — without accessing auction sources directly.

---

## Solution

Full-stack production web application:

- **Frontend** — React + TypeScript (Vite) for search and listing UI
- **Backend** — Express server for API routing and data handling
- **Data** — SQLite for local storage, Supabase for cloud data layer
- **External API** — [auction-api.app](https://auction-api.app) for auction vehicle data

---

## Architecture

```mermaid
flowchart LR
    UI["React + Vite<br/>(TypeScript)"] --> EXP["Express<br/>(API server)"]
    EXP --> SQLITE[("SQLite<br/>local")]
    EXP --> SUPA[("Supabase<br/>cloud DB")]
    EXP --> EXTAPI["auction-api.app<br/>(external API)"]
```

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend | Express |
| Local DB | SQLite |
| Cloud DB | Supabase |
| External API | auction-api.app |

---

## Challenges

| Challenge | Approach |
|---|---|
| **External auction API integration** | Express proxy layer for auction-api.app |
| **Data persistence across sessions** | SQLite + Supabase |
| **Search performance** | Vite build, TypeScript type safety, optimized listing queries |

---

## Results

- Hundreds of thousands of auction listings searchable through unified interface
- Production vehicle search platform connected to US insurance auction data
- Full-stack TypeScript application — React frontend, Express backend
- External auction API integrated into unified search interface

---

## Key Features

- Vehicle search from US insurance auctions
- React + TypeScript frontend (Vite)
- Express API backend
- SQLite and Supabase data storage
- Integration with auction-api.app

---

## Screenshots

**Search interface**

![Search interface](screenshots/search.png)

**Admin panel — model catalog**

![Admin panel](screenshots/admin.png)

---

## Contact

[@vladimirr124](https://t.me/vladimirr124)

**Tags:** `react` · `typescript` · `vite` · `express` · `sqlite` · `supabase`
