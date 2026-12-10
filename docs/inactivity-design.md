# Weather API fork: decide between historical reference and a supported adapter

Review date: 2026-12-10 (UTC)

<!-- factory-inactive-repo-design:v1 -->

## What the repository does

This Ruby gem exposes Yahoo weather data through `Weather.lookup`, response objects, forecasts, and units. The [README](https://github.com/TomYang1993/weather-api/blob/f5c5205c55539b5bd6446163e64700a029916f85/README.md) describes a Yahoo XML RSS wrapper; the [implementation](https://github.com/TomYang1993/weather-api/blob/f5c5205c55539b5bd6446163e64700a029916f85/lib/weather-api.rb) actually requests a YQL JSON endpoint over HTTP. That distinction matters before promising working examples.

## Current state and inactivity

- Latest default-branch commit and last development commit: [f5c5205, “Update version”](https://github.com/TomYang1993/weather-api/commit/f5c5205c55539b5bd6446163e64700a029916f85), 2015-06-16 17:43:48 UTC. The diff changes the gem version from 1.1.1 to 1.2.0.
- Inactivity: **4,195 full days**, measured from commit time, not repository update time. The only branch is `master`; no other branch indicates newer work. Only proven workflow-generated design commits would be excluded; none were found.
- Owned fork of [stewart/weather-api](https://github.com/stewart/weather-api). The [default-branch comparison](https://github.com/TomYang1993/weather-api/compare/stewart:master...TomYang1993:master) reports 0 ahead and 14 behind at review time. This is fork-local inactivity, not a claim about upstream inactivity.
- The source has a structured gem API and recorded test fixtures. A historical/reference fork is a plausible interpretation; actual consumers and the owner's reason for keeping it are unknown.

## Outstanding work, CI, and dependency signals

- Open issues: 0 visible; the fork's issue tracker is disabled. Open PRs: 0. No published GitHub releases were returned. There are no unresolved local issue/PR items to prioritize from those feeds.
- Default-branch Actions runs: 0; head check runs: 0; commit statuses: 0. The status endpoint's empty aggregate is not evidence of a pending or passing build. [`.travis.yml`](https://github.com/TomYang1993/weather-api/blob/f5c5205c55539b5bd6446163e64700a029916f85/.travis.yml) lists historical Ruby targets; external Travis results were not checked.
- The [gemspec](https://github.com/TomYang1993/weather-api/blob/f5c5205c55539b5bd6446163e64700a029916f85/weather-api.gemspec) constrains `chronic ~> 0.10.2`, `map ~> 6.5.1`, and RSpec `~> 2.14.1`; `json` is unconstrained. No tracked lockfile, Dependabot/Renovate configuration, or dependency-maintenance PR was found.
- Endpoint availability, current gem support, and advisory exposure are **unverified**. No live provider calls, dependency resolution, builds, or tests ran. This is not a security audit.

## Recommended direction

Prefer **documentation work and maintain-as-is** until a real consumer requires revival. Describe this as a historical fork, distinguish README claims from the transport in source, and avoid presenting recorded fixtures as proof of a working provider. Age alone does not justify upgrading dependencies or archiving.

Alternative: targeted adapter maintenance, but only after choosing a provider and a compatibility contract. Blindly syncing 14 upstream commits is not a design decision or evidence of restored service.

## Proposed next steps and design

### Now: clarify intended use (1–2 hours)

1. Owner confirms whether any application uses this fork and whether it is a reference snapshot or maintained gem.
2. Propose a short status note describing the YQL transport and separating historical examples from verified examples.
3. Document the existing contract: WOEID input, Celsius default, unit handling, response fields, and failure behavior.

Acceptance: a reader can identify intended use, transport assumptions, and supported behavior without assuming the external service works. No API, dependency, or fixture changes are included here.

### Next: only if revival is approved (1–3 engineering days for a spike)

1. Verify provider documentation, licensing, endpoint availability, authentication, and rate limits against authoritative sources.
2. Design a provider adapter that keeps `Weather.lookup` callers stable or explicitly documents unavoidable incompatibility, including WOEID conversion and missing fields.
3. Propose offline contract cases for invalid location, units, malformed payload, timeout, and provider errors. The [VCR setup](https://github.com/TomYang1993/weather-api/blob/f5c5205c55539b5bd6446163e64700a029916f85/spec/spec_helper.rb) records new episodes, so a future harness needs an explicit no-network mode.

Acceptance: a separate proposal includes a provider decision, field mapping, migration cost, and reproducible offline validation plan. Risks are provider discontinuity, licensing, accidental live calls, and misleading compatibility claims.

### Optional

After the consumer decision, assess upstream changes individually. Consider archive only if the owner confirms there are no consumers and wants an immutable historical record. No settings changes are proposed for this PR.

## Owner decisions and evidence

- Is this a historical reference, a dependency of another application, or a fork intended for upstream contribution?
- If revival is needed, must the WOEID-based interface remain compatible?
- Who will own provider access and ongoing maintenance?

Primary evidence: [source tree](https://github.com/TomYang1993/weather-api/tree/f5c5205c55539b5bd6446163e64700a029916f85), [PR feed](https://github.com/TomYang1993/weather-api/pulls), [Actions](https://github.com/TomYang1993/weather-api/actions), and the pinned files above. Branch comparisons and feed counts are snapshots, not permanent guarantees.

This proposal is design/documentation only. It contains no implementation changes and makes no build/test validation claim.
