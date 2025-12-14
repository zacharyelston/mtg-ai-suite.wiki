# MTG AI Suite Wiki

Welcome to the MTG AI Suite documentation wiki.

## Quick Links

- [[Features]] - Feature set by version + issue triage checklist
- [[Replit Agent Worklist]] - Prioritized tasks organized by architecture layer
- [[Multi Backend Architecture]] - Mobile frontend + self-hosted backends design
- [[Release Schedule]] - Phased release plan with vector DB and containers

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              FRONT                                       │
│                       (frontend/ directory)                              │
├─────────────────────────────────────────────────────────────────────────┤
│                               API                                        │
│                    (crates/mtg-server/src/api/)                         │
├─────────────────────────────────────────────────────────────────────────┤
│                             SERVER                                       │
│                  (crates/mtg-server/src/services/)                      │
├─────────────────────────────────────────────────────────────────────────┤
│                               DB                                         │
│                    (crates/mtg-server/src/db/)                          │
├─────────────────────────────────────────────────────────────────────────┤
│                             CONFIG                                       │
│                      (.env, config.rs, .replit)                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Layer Responsibilities

| Layer | Directory | Responsibility |
|-------|-----------|----------------|
| **FRONT** | `client/` | UI components, camera access, API calls, offline caching |
| **API** | `crates/mtg-server/src/api/` | HTTP routes, request parsing, response JSON |
| **SERVER** | `crates/mtg-server/src/services/` | Core logic, card matching, image processing |
| **DB** | `crates/mtg-server/src/db/` | Database queries, migrations, data models |
| **CONFIG** | `.env`, `config.rs` | Environment config, secrets, feature toggles |

## Getting Started

1. Clone the repository
2. Follow [REPLIT_SETUP.md](https://github.com/zacharyelston/mtg-ai-suite/blob/develop/REPLIT_SETUP.md) for environment setup
3. Check the [[Replit Agent Worklist]] for implementation tasks

## Documentation

| Document | Description |
|----------|-------------|
| [ARCHITECTURE.md](https://github.com/zacharyelston/mtg-ai-suite/blob/develop/ARCHITECTURE.md) | Core architecture and coding standards |
| [PRD_FRONTEND.md](https://github.com/zacharyelston/mtg-ai-suite/blob/develop/docs/PRD_FRONTEND.md) | Mobile PWA product requirements |
| [PRD_BACKEND.md](https://github.com/zacharyelston/mtg-ai-suite/blob/develop/docs/PRD_BACKEND.md) | Backend API requirements |

## GitHub Issues

See [open issues](https://github.com/zacharyelston/mtg-ai-suite/issues) for current work items, each tagged with architecture layer comments
