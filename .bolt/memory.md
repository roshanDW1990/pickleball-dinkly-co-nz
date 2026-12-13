# Project memory

## Product intent & audience

- "Dinkly" is a sports league management web app built with Vite + React.
- Public pages: Home, Upcoming Leagues, Standings, Results, Match History, info pages.
- Member features: account creation, sign-in, league entry payment, match result submission, member dashboard.
- Admin area exists separately.
- Contact form present.
- Target audience: league players/members and visitors browsing league info.
- Likely New Zealand-based (NZ privacy rules referenced; domain dinkly.co.nz).

## Brand personality & voice

- Friendly but tidy and trustworthy tone.
- Prioritizes user trust via transparency (cookie consent, privacy policies).

## Visual design & UX direction

- Styling via Tailwind CSS; icons via lucide-react; no extra UI/icon packages.
- Cookie notice planned as a small, tidy banner with Accept/Decline matching Dinkly's style; footer to include cookie preference management and policy links.
- Auth-facing errors should be friendly and human ("trouble connecting, try again shortly"), never raw technical messages like "Failed to fetch".

## Decisions, constraints & rationale

- Backend database is Supabase (free plan).
- GA4 planned (Measurement ID stored separately; never keep credential-like values in memory). GA runs on live site only, not in Bolt preview; admin area excluded from tracking.
- Cookie consent gate: GA loads only after visitor accepts; choice remembered for future visits. No PII sent to GA.
- Planned GA events: account creation, sign-in, payment start, payment complete, match result submission.
- Existing Cookies Policy currently states analytics are NOT used — must be updated alongside Privacy Policy before enabling GA.
- Republish step required after deploy for changes/analytics to go live.
- Recurring "Failed to fetch" on sign-in diagnosed as Supabase free-tier auto-pause after ~1 week inactivity; data retained; user must resume project in Supabase dashboard. Supabase Pro suggested as permanent fix.
- Friendly connection-error message ("We're having trouble connecting right now. Please try again in a few minutes.") implemented across sign-in, sign-up, email verification, and password reset.
- Old demo login credentials removed from the sign-in form (no credentials stored anywhere).

## Open questions & assumptions

- Cookie notice vs. always-on GA: awaiting user decision; consent banner recommended as safer option.
- Whether signed-in members' dashboard visits should be tracked, or only public pages.
- Whether additional events (e.g., contact form submissions) should be tracked beyond the planned list.
- Supabase may still be paused; sign-up/payment event tracking only observable once resumed and auth flows are live.
- Assumption: user will either upgrade Supabase or periodically resume it; expect repeat pausing otherwise.