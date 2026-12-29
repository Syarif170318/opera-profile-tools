# OPERA Profile Tools

Desktop tools that update large numbers of OPERA Cloud profiles from CSV files.

## What it does
- Bulk update of user-defined fields for guest, agent, company, group and source profiles
- Bulk update of profile details such as nationality, birth date and ID fields
- Migration of profile data to an external database, with resume after interruption
- Job queue with progress, errors and result per row
- Encrypted configuration protected by a PIN

## Overview
```mermaid
flowchart LR
  C[CSV file] --> U[Desktop app] --> Q[Job queue] --> O[OHIP CRM APIs]
  Q --> R[Logs and results]
```

## How it works

```mermaid
sequenceDiagram
  actor U as User
  participant A as Desktop app
  participant Q as Job store
  participant O as OHIP
  U->>A: Unlock config and upload CSV
  A->>Q: Create job with one row per profile
  loop Each row
    A->>O: Update profile
    O-->>A: Result
    A->>Q: Save status
  end
  A-->>U: Progress and error list
```

## What is inside

| Module | Responsibility |
| :--- | :--- |
| UDF engine | Builds user defined field updates per profile type |
| Bulk update | Nationality, birth date and ID fields from Excel or CSV |
| Migration engine | Profile data to an external database with resume |
| Security | Encrypted configuration with PIN |

## Engineering details

- Token refresh during long batch runs
- Downloadable input templates
- Built as Windows desktop applications

**Stack:** Python, Flask, pywebview, SQLite, Oracle OHIP

---

## 🔒 Source code

The **full source code of this project exists and is kept in a private repository**. This page is the public overview. I can show the code and a live demo during an interview.
