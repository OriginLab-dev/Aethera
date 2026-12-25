# Aethera

**Turn your real-life goals into quests, missions, and personal progression.**

Aethera is an Android-first personal growth app with an elegant fantasy identity. It helps people turn meaningful real-world goals into manageable plans, daily missions, and measurable progress.

## Product principles
- Real-life progress first: learning, fitness, discipline, and other personal development goals.
- AI is an assistant, not the authority: AI drafts plans and explains missions; trusted application logic controls completion, XP, levels, ranks, and streaks.
- User approval: users review and approve AI-generated plans before activation.
- Sustainable progress: realistic workloads, rest, recovery plans, and no guilt-based punishment.
- Privacy and safety: user-owned data, clear permissions, and account deletion/export.
- Zero-budget development: prefer free tiers and local tools; never silently enable paid services or unexpected billing.
- Core features must remain usable when AI is unavailable.

## Planned technology
- React Native + Expo + TypeScript (Android first)
- Supabase (Auth, PostgreSQL, Storage, Edge Functions)
- Expo Notifications
- GitHub

Supabase is the single backend for the MVP; Firebase is not part of the planned stack.

## Development phases
1. **Foundation** — Expo project, Supabase connection, authentication, profile, and dashboard.
2. **Goals & plans** — goal setup, assessment, AI provider adapter, plan drafts, review, and approval.
3. **Missions & progression** — submissions, secure completion, XP ledger, levels, ranks, achievements, and streaks.
4. **AI assistant** — mission explanations, plan adjustments, and progress reports.
5. **Polish** — history, notifications, offline handling, accessibility, and UX improvements.
6. **Release readiness** — security review, tests, privacy controls, and Android release preparation.

## Repository workflow
- `main` is the stable branch. Changes should reach it through reviewed pull requests.
- Use `friend` for collaborator work when the collaborator has repository write access.
- Otherwise, the collaborator should fork the repository and open a pull request.
- Never commit API keys, passwords, Supabase service-role keys, or other secrets.

## Getting started
The Expo application scaffold will be added in Phase 1. Follow the app-level README and setup instructions once the scaffold is committed.

## Project documentation
See [Phase 1 Foundation](docs/PHASE-1-FOUNDATION.md) and [Contributing](CONTRIBUTING.md). Product requirements, architecture, database design, AI strategy, progression mechanics, UI/UX, security, roadmap, and release planning are maintained in the Aethera project workspace.
