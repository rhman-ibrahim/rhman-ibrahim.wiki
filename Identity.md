# Identity

## What is Identity

**Identity** is a stateless authentication and authorization system built for modern web applications.  
It provides secure user management with fine-grained permissions, token-based sessions, and detailed activity logging — all designed for clarity, extensibility, and integration with any frontend.

Unlike many auth systems that rely on complex role hierarchies or external packages, **Identity** prioritizes **explicit control**, **auditability**, and **self-contained logic**.

---

## Core Features

- **JWT Authentication**  
  Stateless access and refresh tokens for scalable session handling.  

- **Dynamic Permissions**  
  Define and manage permissions programmatically via fixtures — no hardcoded role logic.  

- **Distinct Roles & Groups**  
  Users can belong to multiple groups or roles, each with their own permissions — without nesting or inheritance.  

- **Token Blacklisting**  
  - Access tokens are blacklisted on sign-out or refresh.  
  - Refresh tokens expire automatically after 6 days or on account deactivation.  

- **Comprehensive Logging**  
  All user actions (except `GET` requests) are logged for auditing and behavior analysis.  

- **Secure Recovery System**  
  Unique recovery and deactivation keys generated and stored as UUID strings for account safety.  

- **Minimal Exposure**  
  The public API only reveals user count and log interaction count — nothing more.  

- **Full Documentation**  
  Each endpoint and file includes detailed inline and external documentation for quick understanding and maintenance.

---

## How it was built

**Identity** is developed with **Django** and **Django REST Framework**, designed to be modular, transparent, and production-ready.

- **Frameworks:** Django + DRF for RESTful API structure  
- **Authentication:** Custom JWT handling with token blacklisting  
- **Database:** PostgreSQL for relational data integrity  
- **Caching:** Redis for session and token management  
- **Security:** UUID-based identifiers, strict permission checks, and logged actions  
- **Integration:** Works seamlessly with any frontend (React, Vue, etc.) through REST endpoints  
- **Documentation:** Auto-generated API docs, plus structured per-file explanations

---

## Why it was built

**Identity** was created to serve as the backbone of future projects — a unified, reliable authentication layer for both personal and open-source systems.  

Its goal is to **eliminate repetitive auth setup**, **improve transparency**, and **offer a developer-friendly foundation** for managing users, tokens, and permissions in real-world production apps.

---

> _“Identity isn’t just who signs in — it’s how the system remembers, protects, and empowers them.”_