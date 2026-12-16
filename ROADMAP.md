# CSFC development roadmap

**Stable release for members — Website V1.4.** The repository includes the V1.4.1 performance and accessibility patch. Club Management System V1.1 remains separate. Keep the member site stable while the club gathers feedback.

This is the single planning document for both systems. All milestones below are proposals. No release dates or feature work have been approved. Record changes in priority, decisions and progress here. Keep private records and member-specific feedback out of this public file.

## Website

| Proposed release | Member benefit | Completion criteria |
| --- | --- | --- |
| V1.5 · Match history and statistics | Browse results by season and see team records, appearances, goals, assists and top scorers. | A result correction updates all affected totals once. Missing player data is clearly marked. See the implementation plan below. |
| V1.6 · Club history | Explore a bilingual timeline, tournament finishes, trophies and season records. | Each entry has a verified date or year, approved translations and permission for any media. Link to V1.5 match IDs where available. |
| V1.7 · Player profiles | See approved season summaries and milestones on existing profiles. | Reuse V1.5 totals. Preserve profile URLs and jersey numbers. Omit unavailable sections and honor consent withdrawals. |

### V1.5 implementation plan

1. **Agree on counting rules.** The committee chooses season boundaries, eligible competitions and friendlies, shootout treatment, forfeits, own goals, assist attribution and leaderboard ties. Decide how far back reliable records extend.
2. **Pilot the data model privately.** Use synthetic fixtures first. Keep existing Events IDs and display scores. Test optional fields for season, competition, CSFC goals, opponent goals and inclusion in statistics. Avoid extracting totals from free-text scores.
3. **Validate results before publishing.** Count each eligible completed match once. Exclude cancelled, postponed, upcoming and incomplete results. Derive played, wins, draws, losses, goals for, goals against and goal difference. Check that played equals wins plus draws plus losses.
4. **Verify player contributions.** Use one row per event ID and stable player ID with confirmed participation, goals and assists. A bench listing alone does not count as an appearance. Flag duplicates, unknown IDs and inconsistent goal totals for review. Keep unrecorded values distinct from zero.
5. **Publish incrementally.** Start with match history and team totals. Add player statistics only after coverage and consent are confirmed. Prefer approved season summaries from Sheets for public player totals. Keep raw submissions and reviewer notes private. Preserve all six existing feeds and support older rows without new fields.
6. **Test corrections and fallback behavior.** Include a win, draw, loss, postponed fixture, missing score, unused substitute, duplicate and corrected result. A 2–1 win, 0–0 draw and 1–3 loss should yield three matches, one of each outcome, three goals for, four against and a goal difference of −1. Confirm older events remain readable when statistics are unavailable.

## Private Club Management System

| Proposed release | Scope | Completion criteria |
| --- | --- | --- |
| V1.2 · Attendance | Link private registrations to events, record actual attendance separately from RSVPs and produce committee summaries. | Duplicate responses and corrections reconcile by event and member. Attendance stays private and separate from match appearances. |
| V1.3 · Membership and finance | Review membership renewals, dues and payment reconciliation in restricted administrative sheets. | Agree on access, retention and correction procedures first. Test with synthetic data. No financial fields or personal records enter website feeds. |

## Release checks

- Before starting a milestone, confirm its scope and resolve open decisions with the owner. Keep website and management releases independent.
- Check English and Khmer, desktop, tablet and phone layouts, keyboard use, existing profile links, CMS refresh, failed feeds and image fallbacks. Compare performance and accessibility with the stable release.
- Review public data for consent, document schema changes and prepare a rollback path. Obtain explicit approval before committing, pushing or deploying.

## Later ideas to evaluate

- Generate permanent, individually shareable pages for selected stories, matches or profiles if members need distinct search results and social previews. Preserve existing hash links.
- Add automated checks for CMS headers, duplicate IDs, broken lineup references and outdated bundled data.
