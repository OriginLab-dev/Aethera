# Phase 1 — Foundation

## Goal
Create the smallest reliable Aethera foundation before implementing AI or game mechanics.

## Scope
- [ ] Create the Expo + React Native + TypeScript app scaffold.
- [ ] Confirm Expo SDK version and use SDK-matched package versions.
- [ ] Establish a simple, consistent navigation structure.
- [ ] Create a Supabase project using the free tier.
- [ ] Configure Supabase URL and publishable/anon key through environment configuration.
- [ ] Create profile and player_stats tables.
- [ ] Enable and test Row Level Security (RLS) for user-owned records.
- [ ] Implement sign-up, sign-in, and sign-out.
- [ ] Create and persist the player profile.
- [ ] Build a basic dashboard that reads the signed-in player's data.
- [ ] Add loading, empty, and error states.

## Not in Phase 1
- AI plan generation or chat
- Goals and mission generation
- XP awards, levels, ranks, streaks, or achievements
- Payments, subscriptions, or paid API dependencies

## Exit criteria
- [ ] App starts on Android.
- [ ] A user can register, sign in, and sign out.
- [ ] Profile data persists in Supabase.
- [ ] A user can only access their own profile and player stats.
- [ ] Dashboard displays the current player's data.
- [ ] RLS checks have been tested.
- [ ] No secrets are committed to Git.
- [ ] Phase 1 setup instructions are documented.
