# Brain Tease Math 2.0

**Company:** Enlightened Value Entertainment LLC  
**Repository:** `Brain-Tease-Math-V2` (Private)  
**Status:** Development Environment Initialized — Pre-Audit Setup Phase

---

## Project Objective

Brain Tease Math 2.0 is a completely separate, ground-up, professionally engineered rebuild of the existing **Brain Tease Math** platform.

The original Brain Tease Math application remains operational and serves as the authoritative reference for all existing functionality, gameplay mechanics, artwork, branding, mathematical formulas, subscriptions, analytics, and user experiences. This V2 repository and its Replit development environment are strictly isolated from the original application's repository, database, secrets, domains, App Store listings, and production infrastructure.

---

## Planned Platform Scope

> **Note:** The following components represent the planned target scope. None are implemented during the initial setup phase, and the final monorepo folder structure and framework versions will not be locked until the original application has been audited.

1. Brain Tease Math iOS application (React Native / Expo / Reanimated / Skia / EAS)
2. Brain Tease Math gaming website (Next.js)
3. Brain Tease Math teacher dashboard website (Next.js)
4. Brain Tease Math marketing website (Next.js)
5. Shared backend API (Node.js / TypeScript)
6. Centralized PostgreSQL database (Drizzle ORM)
7. Real-time multiplayer infrastructure (WebSockets)
8. Shared authentication system
9. Shared subscription and entitlement management
10. Shared analytics and progression systems

---

## Collaborative Workflow (GitHub as Source of Truth)

This project is developed collaboratively through GitHub by **Replit Agent** and **ChatGPT/Codex** (and any authorized human or external contributors).

- **GitHub (`origin`) is the central source of truth** for the Brain Tease Math 2.0 codebase.
- **Default branch:** `main`
- **Workflow:** Feature branches, pull requests, code reviews, automated testing, and incremental documented sessions.
- **No automatic production deployments** are enabled.
- **Never force push** or overwrite remote or uncommitted local changes.

### Safely Synchronizing Changes Between GitHub and Replit

GitHub changes do **not** automatically appear in the Replit workspace. Always synchronize explicitly before starting new work:

1. **Check local workspace state first:**
   ```bash
   git status
   ```
   Do not discard uncommitted local work. Commit or stash local changes before pulling.

2. **Fetch remote updates from GitHub without modifying your working tree:**
   ```bash
   git fetch origin
   ```

3. **Inspect incoming commits before merging:**
   ```bash
   git log HEAD..origin/main --oneline
   ```

4. **Pull changes safely (fast-forward only on `main`):**
   ```bash
   git pull --ff-only origin main
   ```
   If `main` has diverged, inspect the differences and coordinate or merge cleanly via a branch and pull request rather than force pushing.

5. **Work on feature branches for non-trivial changes:**
   ```bash
   git checkout -b feat/<short-description>
   # make changes, run tests, update docs
   git add <files>
   git commit -m "<clear descriptive message>"
   git push -u origin feat/<short-description>
   ```

---

## Initial Documentation Map

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Permanent development rules and multi-agent collaboration standards |
| `.env.example` | Template of expected environment variable keys (no real secrets) |
| `docs/PROJECT_OVERVIEW.md` | High-level platform overview, target components, and quality goals |
| `docs/DEVELOPMENT_PROGRESS.md` | Chronological log of completed milestones and active work |
| `docs/FEATURE_INVENTORY.md` | Audit and parity tracker for all 60+ existing and planned game modes and features |
| `docs/KNOWN_ISSUES.md` | Tracked bugs, parity gaps, and technical limitations |
| `docs/ARCHITECTURE_DECISIONS.md` | Architecture Decision Records (ADRs) and version-selection rationale |
| `docs/TESTING_CHECKLIST.md` | Verification matrix for gameplay, web, iOS, API, multiplayer, and security |
| `docs/CHANGELOG.md` | Versioned history of notable repository changes |

---

## Environment & Security Isolation

- This workspace is completely independent from the original Brain Tease Math production environment.
- Never connect to the original production database or import real customer/student records.
- Never reuse production secrets, API keys, or live payment credentials.
- Copy `.env.example` to a local `.env` (gitignored) or configure Replit Secrets when development begins.
