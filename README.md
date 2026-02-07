# Windsurf Mini Hands-on Repo
A single ultra-mini app to experience **Plan mode / Skills / Cascade Hooks / AGENTS.md / App Deploys** end-to-end.

## App Overview
**Tiny Todos** is a tiny web app where you can add, complete, delete todos, and filter the list by **All / Active / Done**.  
Data is stored in **LocalStorage** (no DB, no auth).

This repo is not about building features—it’s about practicing Windsurf workflows:

- **Plan mode** (design → implementation flow)
- **Skills** (reusable “work patterns”)
- **Cascade Hooks** (guardrails enforced by mechanisms)
- **AGENTS.md** (directory-scoped instructions)
- **App Deploys** (preview deployment + sharing)

---

## Prerequisites
- Node.js 18+ (20+ recommended)
- npm
- Windsurf available (Plan mode / Skills / Hooks / App Deploys)

---

## Goals (Definition of Done)
You can say “done” if you can:

- Create an implementation plan in **Plan mode** and carry it into coding
- Invoke `@react-component` Skill to generate/refactor components
- Confirm Hooks block dangerous commands and `.env` writes
- Follow directory-scoped rules from **AGENTS.md**
- Publish a preview URL using **App Deploys**

---

## High-level Flow
1. Create a Vite app → run it locally
2. Add **AGENTS.md** rules (repo-wide + directory-level)
3. Add two **Skills** (React component / Deploy preview)
4. Add **Hooks** to enforce guardrails
5. Use **Plan mode** to design → Implement to build
6. Trigger Skills explicitly for parts of the build
7. Intentionally trigger Hooks and observe blocks
8. Deploy via **App Deploys** and share URL

---

## Setup (one-time)
### 1) Create the project
```bash
npm create vite@latest windsurf-miniapp -- --template react-ts
cd windsurf-miniapp
npm install
npm run dev
