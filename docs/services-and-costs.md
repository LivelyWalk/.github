# External services and costs

Every third-party service LivelyWalk pays for or could incur usage charges
on, in one place. This file is the source of truth for "what are we running,
and on whose dime."

**Rule: any new paid service, API, or hosting provider added to any repo
must be logged here in the same change that adds it** — update this table
and the "Open questions" section (if the plan/cost isn't yet confirmed)
before merging. Confirmed cost info, including actual plan tiers and
monthly figures, is intentionally not written here from guesses — use the
`✅`/`❓` status to tell confirmed facts from agent-inferred guesses, and ask
the account owner rather than assume.

## Active services

| Service | Used for | Where configured | Plan / cost | Status |
|---|---|---|---|---|
| GitHub (LivelyWalk org) | Source hosting, private repos, Teams, Projects v2 board; since 2026-12-18 also branch rulesets on the app repos (no direct pushes to `main`, `livekit-v1`, `release/**`) | org settings | Team plan since 2026-12-18 (owner decision): $4 per user per month (github.com/pricing, 2026-12-18), 3 seats = $12/month. Every account with any access to a private repo takes a seat, testers included | ✅ confirmed |
| Cloudflare Workers | Hosts `livewalk-marketplace-api` at `api.livelywalk.com`; since TICKET-84 also a second Worker, `livewalk-marketplace-api-release` (workers.dev), the release API that release-test builds use; plus a second Hyperdrive, `livewalk-db-release` | `livewalk-marketplace-api/wrangler.toml` (`[env.release]`), `CLOUDFLARE_API_TOKEN` secret, the release Worker's own secrets | Free plan (whether both Workers fit the free plan's shared daily request limit is unconfirmed) | ✅ confirmed (release Worker: ❓ unconfirmed) |
| Cloudflare Registrar | Owns the `livelywalk.com` domain | n/a (registrar account) | ~€11, believed to be the annual renewal (seen on last invoice; billing cadence not separately verified) | ✅ confirmed (cadence: best guess) |
| Neon (Postgres) | Database behind the API, via Cloudflare Hyperdrive | `wrangler.toml` `[[hyperdrive]]` binding | Free plan — **this is why it hit a hard usage limit and caused a real outage on 2026-11-10**; expected behavior on this tier, not a bug. Worth an upgrade if it recurs. | ✅ confirmed |
| Neon (Postgres) — release branch | Database for the release API (TICKET-84): a Neon **branch** of the production project, cleaned of real people's data before use, replaced at each handover (first one: `release-wave-2-a`, 2026-12-14, no expiry) | branch in the production Neon project; `wrangler.toml` `[[env.release.hyperdrive]]` binding | Free plan: up to 10 branches per project (owner, 2026-12-13). A branch shares the project's compute-hour and storage allowance, so heavy testing can eat into production's free-plan budget (unconfirmed how much) | ✅ confirmed (shared allowance: ❓ unconfirmed) |
| LiveKit Cloud | Video/audio for live guide↔traveler sessions | `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET` secrets, `LIVEKIT_WS_URL` in app configs | Free plan. The release API (TICKET-84) shares production's project and minutes, with its own API key (owner decision 2026-12-14) | ✅ confirmed |
| Mapbox | Place search / map rendering in both apps; walking routes (Directions API) for the planned route line and, since TICKET-102, live walk progress on mobile and web (one request per live view load). Fit on the free plan at our volume unconfirmed | `MAPBOX_TOKEN_MOBILE`, `MAPBOX_TOKEN_WEB`, `VITE_MAPBOX_TOKEN` | Free plan | ✅ confirmed |
| Geoapify | Points-of-interest / route attraction lookups (replaced Overpass, TICKET-43); landmark search in the traveler place fields via `GET /api/places/search` (autocomplete, TICKET-80 - one request per debounced search, sharing the same daily free-plan budget); walking-route length for the walk-fit check via Routing API `mode=walk` (TICKET-132 - 1 credit per two-point route, called on each estimate and each request created, same budget). Whether the free plan's 3,000 credits/day cover all three uses at our volume is unconfirmed | `GEOAPIFY_API_KEY`, `livewalk-marketplace-api/src/places.js`, `src/routing.js` | Free plan. The release API (TICKET-84) has its own key in a second project of the same account (owner decision 2026-12-14); whether the daily credits are counted per project or per account (and so still shared with production) is unconfirmed | ✅ confirmed (credit split: ❓ unconfirmed) |
| Expo EAS | Builds guide + traveler Android APKs (frequent — every test-build cycle) | `eas.json` in both app repos | Starter plan, $19/month | ✅ confirmed |
| AssemblyAI | Speech-to-text for the voice-command-recognition epic (TICKET-47+), provider decided 2026-11-11 | Not yet wired into code | **Not configured yet** — no account/plan set up; needs doing before TICKET-48 implementation starts | ✅ confirmed (as: not set up) |

## Ongoing fees (confirmed recurring charges)

Only charges confirmed in the table above. Update this list in the same change as the table.

| Service | Charge | Since |
|---|---|---|
| Expo EAS (Starter) | $19/month | before 2026-11 |
| GitHub Team (LivelyWalk org) | $4 per user per month; 3 seats = $12/month | 2026-12-18 |
| Cloudflare Registrar (`livelywalk.com`) | ~€11, believed yearly (cadence unconfirmed) | n/a |

Monthly total: $31/month, plus the domain renewal.

## Open questions for the account owner

- Confirm the €11 Cloudflare Registrar charge is actually annual (not some other cadence) next time it's convenient to check.
- AssemblyAI plan/account still needs to be set up for real before the voice epic's implementation tickets (TICKET-48+) can use it live.

- TICKET-84 release API: does Geoapify count free daily credits per project or per account? And how much of Neon's free compute-hour allowance does the release branch use?

## History

- 2026-11-11: File created, every service inventoried as unconfirmed.
- 2026-11-11: Account owner confirmed plan/cost for every service. All on free tiers except Expo EAS (Starter, $19/mo) and the Cloudflare-registered domain (~€11, believed annual). AssemblyAI confirmed not yet configured.
- 2026-11-16: TICKET-84 adds a staging environment: a second Cloudflare Worker, a separate Neon project, and (by default) shared LiveKit and Geoapify quotas. Plan fit unconfirmed.
- 2026-12-14: TICKET-84 reworked from staging into the release API: release Worker and Hyperdrive on Cloudflare, a cleaned Neon branch instead of a second project, shared LiveKit minutes (own key), and a separate Geoapify key in the same account.
