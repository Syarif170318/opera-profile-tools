# OPERA Profile Tools

Desktop tools that update large numbers of OPERA Cloud profiles from CSV files.

## What it does
- Bulk update of user-defined fields for guest, agent, company, group and source profiles
- Bulk update of profile details such as nationality, birth date and ID fields
- Migration of profile data to an external database, with resume after interruption
- Job queue with progress, errors and result per row
- Encrypted configuration protected by a PIN

## Flow
```mermaid
flowchart LR
  C[CSV file] --> U[Desktop app] --> Q[Job queue] --> O[OHIP CRM APIs]
  Q --> R[Logs and results]
```

**Stack:** Python, Flask, pywebview, SQLite, Oracle OHIP

---

*Portfolio showcase. The source code is private and is not distributed. A demo and technical discussion are available on request.*
