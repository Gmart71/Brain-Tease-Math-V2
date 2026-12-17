# AGENTS.md — Brain Tease Math 2.0 Development Instructions

**Project:** Brain Tease Math 2.0  
**Company:** Enlightened Value Entertainment LLC  
**Applies to:** Replit Agent, ChatGPT/Codex, and all AI or human contributors working in this repository.

---

## Permanent Project Development Rules

1. The original Brain Tease Math application is the primary reference for existing functionality.
2. Never modify the original application's repository, database or production infrastructure.
3. Preserve all existing game mechanics unless an intentional change has been approved by the project owner.
4. Preserve existing scoring formulas, ranking calculations, subscription permissions and reward structures unless explicitly approved.
5. Never silently remove an existing feature.
6. Document missing, incomplete and intentionally changed functionality.
7. Maintain compatibility between the mobile application and all three websites.
8. Avoid unnecessary duplication of code and business logic.
9. Maintain strict TypeScript standards where practical.
10. Prioritize smooth gameplay, efficient rendering and responsible memory management.
11. Ensure timers, animations, audio resources, event listeners and network connections are properly cleaned up.
12. Validate sensitive operations on the backend.
13. Never expose private credentials or production secrets.
14. Keep development, testing and production environments isolated.
15. Maintain an accurate development progress document after meaningful changes.
16. Update the feature inventory as existing features are verified and rebuilt.
17. Record architectural decisions and their reasoning.
18. Test completed functionality before marking it complete.
19. Preserve the Brain Tease Math brand identity, including Zylo, all mascot appearances, planets, galaxies and existing visual assets.
20. Do not replace original artwork with generic placeholders without documenting the reason.
21. Coordinate GitHub changes with external developers to prevent conflicting modifications.
22. Check for incoming GitHub changes before beginning new development work.
23. Never discard uncommitted local or external developer changes.
24. Do not claim a feature is complete based solely on successful compilation.
25. Never deploy to production without explicit authorization from the project owner.

---

## GitHub & Multi-Agent Collaboration Protocol

- **Central Source of Truth:** GitHub (`origin` -> `Brain-Tease-Math-V2`, default branch `main`) is the authoritative codebase shared between Replit Agent and ChatGPT/Codex.
- **Sync Before Starting:** Always run `git status` and `git fetch origin` (and review `git log HEAD..origin/main --oneline`) before beginning new work. Do not assume GitHub changes automatically appear in Replit.
- **Branching & PRs:** Use feature branches and pull requests for non-trivial changes. Never force push (`git push --force`) or rewrite shared history.
- **Respect Other Contributors:** Never overwrite or discard uncommitted local changes or commits made by another developer/agent.
- **Documentation Updates:** After meaningful changes, update `docs/DEVELOPMENT_PROGRESS.md`, `docs/FEATURE_INVENTORY.md`, `docs/ARCHITECTURE_DECISIONS.md`, `docs/KNOWN_ISSUES.md`, and `docs/CHANGELOG.md` as applicable.

---

## Database & Security Isolation

- Never connect to the original Brain Tease Math production database.
- Never import real customer or student records. Use synthetic test data only in development and testing.
- Never reuse production authentication secrets, API credentials, or live payment keys.
- Never modify existing App Store listings, production domains, subscription products, or production deployments.
