# Project memory

## Product intent & audience

- "Dinkly" is a sports league management web app built with Vite + React.
- Public pages: Home, Upcoming Leagues, Standings, Results, Match History, info pages.
- Member features: account creation, sign-in, league entry payment, match result submission, member dashboard.
- Admin area exists separately.
- Contact form present.
- Target audience: league players/members and visitors browsing league info.
- Likely New Zealand-based or NZ-focused (NZ privacy rules referenced).

## Brand personality & voice

- Friendly but tidy and trustworthy tone.
- Prioritizes user trust via transparency (cookie consent, privacy policies).

## Visual design & UX direction

- Styling via Tailwind CSS; icons via lucide-react.
- Cookie notice planned as a small, tidy banner with Accept/Decline buttons matching Dinkly's style.
- Footer intended to include links (e.g., cookie preference management, policy links).
- Sign-in form should avoid raw technical errors ("Failed to fetch"); a friendly "trouble connecting, try again shortly" message was proposed (not yet implemented).

## Decisions, constraints & rationale

- Backend database is Supabase (free plan).
- Google Analytics (GA4) planned with Measurement ID: G-QN4NDD66D4.
- GA to run on live site only, not in Bolt preview/testing.
- Admin area excluded from tracking to avoid inflating metrics.
- Cookie consent gate: GA loads only after visitor accepts; choice remembered for future visits.
- No PII (names, emails, phone numbers) sent to GA.
- Planned GA events: account creation, sign-in, payment start, payment complete, match result submission.
- Existing Cookies Policy currently states analytics are NOT used — must be updated alongside Privacy Policy before enabling GA.
- No additional UI/icon packages to be installed beyond the starter's Tailwind + lucide-react stack.
- Republish step required after deploy for analytics to activate live.
- Recurring "Failed to fetch" on sign-in diagnosed as Supabase free-tier auto-pause after ~1 week of inactivity (happened more than once). Data is retained; user must resume the project in the Supabase dashboard. Upgrade to Supabase Pro suggested as permanent fix.
- Old demo login credentials shown on the sign-in form should be removed (pending user approval).

## Open questions & assumptions

- Cookie notice vs. always-on GA: awaiting user decision; consent banner recommended as safer option.
- Whether signed-in members' dashboard visits should be tracked, or only public pages.
- Whether additional events (e.g., contact form submissions) should be tracked beyond the current planned list.
- Supabase may still be paused/disconnected; sign-up/payment event tracking only observable once reconnected and auth flows are live.
- Whether the user wants the friendly connection-error message and demo credential removal implemented (offered, awaiting go-ahead).
- Assumption: user will either upgrade Supabase or periodically resume it; expect repeat pausing otherwise.