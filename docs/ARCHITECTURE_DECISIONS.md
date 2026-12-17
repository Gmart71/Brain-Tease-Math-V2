# Architecture Decisions — Brain Tease Math 2.0

Record significant technical, architectural, and dependency decisions here using lightweight Architecture Decision Records (ADRs).

---

## Decision Index

| ADR | Title | Status | Date |
| --- | --- | --- | --- |
| ADR-001 | GitHub as Central Source of Truth & Environment Isolation | Accepted | 2026-12-17 |
| ADR-002 | Defer Framework Version Locking & Final Monorepo Layout Until Audit | Accepted | 2026-12-17 |

---

## ADR-001: GitHub as Central Source of Truth & Environment Isolation

- **Status:** Accepted
- **Date:** 2026-12-17
- **Context:** Brain Tease Math 2.0 will be developed collaboratively by Replit Agent and ChatGPT/Codex in an environment completely isolated from the original Brain Tease Math production application.
- **Decision:** Use the private GitHub repository `Brain-Tease-Math-V2` (default branch `main`) as the central source of truth. Keep the original repository unlinked as a writable remote, disable automatic production deployments, and isolate all databases, credentials, and test data.
- **Consequences:** All agents and contributors must explicitly fetch and sync from GitHub before starting work, use feature branches/PRs for non-trivial changes, and never force push.

---

## ADR-002: Defer Framework Version Locking & Final Monorepo Layout Until Audit

- **Status:** Accepted
- **Date:** 2026-12-17
- **Context:** The V2 stack targets React Native, Expo, Reanimated, Skia, EAS, Next.js, Node.js, TypeScript, PostgreSQL, Drizzle ORM, WebSockets, and pnpm workspaces, but compatibility with the original application's assets, libraries, and requirements has not yet been audited.
- **Decision:** Do not install application dependencies, lock framework versions, or commit a final monorepo directory layout until the original repository has been audited.
- **Consequences:** The initial GitHub commit contains only project configuration and documentation files, keeping the repository clean for architecture design after audit.

---

## Template for Future ADRs

```markdown
## ADR-NNN: <Short Title>

- **Status:** Proposed | Accepted | Superseded
- **Date:** YYYY-MM-DD
- **Context:** <Problem and constraints>
- **Decision:** <Chosen approach>
- **Alternatives Considered:** <Other options and why they were not chosen>
- **Consequences:** <Tradeoffs, follow-up actions, compatibility notes>
```
