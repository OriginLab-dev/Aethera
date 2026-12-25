# Contributing to Aethera

Thank you for helping build Aethera.

## Branch workflow
1. Never work directly on `main`.
2. Use your assigned feature branch (shared collaborator branch: `friend`).
3. Keep changes focused and use clear commit messages.
4. Open a pull request targeting `main`.
5. Explain what changed, how it was tested, and any setup or database changes.
6. Wait for review before merging.

If you do not have write access, fork the repository and open a pull request from your fork.

## Safety rules
- Never commit API keys, access tokens, passwords, or private user data.
- Never put Supabase service-role credentials in the mobile app.
- Do not add paid services or billing-dependent features without explicit approval.
- Keep XP, levels, streaks, and mission completion decisions in trusted application/backend logic, not AI responses.
- Include loading, error, and empty states.

## Pull request checklist
- [ ] The change has a clear purpose.
- [ ] No secrets or private data are included.
- [ ] Relevant tests or manual checks are described.
- [ ] Documentation is updated where needed.
- [ ] No paid service or unexpected billing requirement was introduced.
