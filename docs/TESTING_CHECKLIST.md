# Testing Checklist — Brain Tease Math 2.0

No feature may be marked complete based solely on compilation. Populate and execute the relevant verification items below before closing any milestone.

---

## 1. Environment & Repository Hygiene
- [x] Private GitHub repository `Brain-Tease-Math-V2` created with `main` default branch
- [x] Replit workspace remote `origin` configured and verified (fetch, push, SHA match)
- [x] `.gitignore` excludes secrets, private keys, build artifacts, and dependency caches
- [x] Database and credentials strictly isolated from original production environment

---

## 2. Automated Test Suites (Planned)
- [ ] Shared math, scoring, and ranking formula unit tests
- [ ] Backend API integration & authorization tests
- [ ] Database schema, migration, and query performance tests
- [ ] WebSocket / real-time multiplayer protocol & reconnection tests
- [ ] Web E2E tests (Gaming Website, Teacher Dashboard, Marketing Website)
- [ ] Mobile component & gameplay regression tests (iOS / Expo)

---

## 3. Gameplay & Parity Verification (Planned)
- [ ] Verified mathematical accuracy and scoring parity against original Brain Tease Math
- [ ] Verified reward, progression, and subscription entitlement parity
- [ ] Verified Zylo, mascot, planet, galaxy, and visual asset fidelity
- [ ] Verified timer, animation, audio, listener, and socket cleanup (no memory leaks)

---

## 4. Performance, Security & Accessibility (Planned)
- [ ] Frame rate, load time, memory usage, and battery checks on target iOS devices
- [ ] Backend validation of all sensitive mutations and entitlements
- [ ] Secret scanning and zero production credential exposure
- [ ] Accessibility review across mobile and web surfaces
