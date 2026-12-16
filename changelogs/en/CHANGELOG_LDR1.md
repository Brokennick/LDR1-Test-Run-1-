# LDR1 — Timeline of changes

Current version: 2.1.17. Ranges refer to functional cycles, not a single release. Deployment dates have not been established. Older milestones draw on the previous functional analysis, some elements of which are still based on prototype titles.

## v2.1.17 — Font pickers
- Compact overlay menus with search and type previews.

## v2.1.16 — Font library
- Thirty local WOFF2 fonts with search, previews, italic and spacing.

## v2.1.15 — Snap guides
- Matching text across both trains aligns on its baseline, with a cyan guide to the reference.

## v2.1.14 — Poster styles
- Sharper Premium text, local fonts, per-item styles and snap guides.

## v2.1.13 — Shared templates
- R4/R5 library with revisions, private backgrounds and a protected original Premium template.

## v2.1.12 — Poster templates
- The generation menu has a larger preview and saved Premium templates with visibility and custom text.

## v2.1.11 — Train posters
- Choose a Premium background and edit text positions. The PNG uses the native background dimensions.

## v2.1.10 — Schedule
- One marker per player per day opens all matching declarations.

## v2.1.9 — Absences
- Members, R4 rotation and Desert Storm show current and upcoming absences. Trains show daily absences without changing assignments.
- Updated Premium poster, direct evidence viewer and responsive tables. Member access requires server activation.

## v2.1.8 — VS performance
- Badges and the chart show affected days. Duplicate calendar markers are grouped and the sources button stays readable.

## v2.1.7 — VS history
- Weekly labels show full absences and reduced activity without changing scores.

## v2.1.6 — OCR overhaul and optimization — VS and Donations
- Mobile batch import: immediate binary snapshot, fallback decoding and local HTTP-compatible archiving. Diagnostics hidden by default. No SQL changes.
- Rank and score recognition, OCR memory, contextual validation, JSON diagnostics, caching and exact percentile, adaptive concurrency with sequential mobile mode. Crowns limited to VIP ranks. No SQL changes.
- Independent reads overlap on supported devices without additional workers. Sequential mode on mobile or limited resources, or via ?ocr=sequential. Concurrency diagnostics added; recognition rules and SQL unchanged.
- Exact percentile calculation on a copy of luminance values, preserving pixel order. Cache, recognition, validation and SQL unchanged.
- Additional donation confirmation using matching reads, digit counts and reliable bounds; ranks bracketed within one capture can be confirmed. Unobserved trailing ranks are distinguished from errors. Recognition, performance and SQL unchanged.
- Additional donation score confirmation based on three matching reads, including two with sufficient positive confidence, corroborated digit count, reliable rank and identity, and consistent bounds. Remaining warnings are retained. Recognition, performance and SQL unchanged.
- Local JSON export of OCR rows, evidence, alternatives, warnings, manual corrections and performance. Recognition unchanged. No SQL changes.
- Local timing report for stages, Tesseract calls and parallel uploads, with copy and JSON export. Recognition and validation unchanged. No SQL changes.
- Shared score bounds for recovery and validation, rank confirmation using reliable physical neighbours, and corroborated readings. Credible ambiguities trigger a targeted reread; rejected readings remain in diagnostics. Rank diagnostics are available in VS. No SQL changes.
- Shared evidence assessment for ranks, identities and scores in VS and Donations. Corroborated scores can be preselected within reliable bounds; incompatible alternatives remain in diagnostics. Saved matches are preserved. No SQL changes.
- Saved matches are reused without a similarity threshold, after exact names and aliases. Missing targets and ambiguous matches remain blocked. No SQL changes.
- Exact matches take priority; uncertain matches remain subject to review and duplicate identities are not reassigned arbitrarily. Identity diagnostics added. No SQL changes.
- Simplified OCR consolidation: isolate suspect scores, reuse consistent readings and check duplicate identities. No SQL changes.
- Score diagnostics are available for Donations and VS. Targeted rereading can run after consolidation; corrections still require manual review. No SQL changes.
- Scores inconsistent with two reliable neighbouring ranks trigger targeted rereading. Corrections require matching readings and remain subject to manual review. No SQL changes.
- Rank reconstruction also uses raw readings and corroborated sequences. Conflicting observations are ranked using reliable neighbouring scores. Alternatives and empty slots are retained. No SQL changes.
- Observed ranks are retained without renumbering by score. Sufficiently corroborated sequences can correct isolated rank errors and preserve gaps. Ambiguous scores remain subject to review. No SQL changes.

## v2.1.1 — Return to normal navigation
- Standalone mode is now available under Administration > Troubleshooting, for administrators only. A return button restores persistent navigation on the current module, including sessions already in standalone mode. No SQL or business logic changes.

## v2.1.0 — Permanent member identities, persistent navigation and CSS foundation
- Trains, R4/R5 rotation and official Desert Storm assignments use member IDs while retaining historical labels. Navigation keeps the menu and toolbar in place across modules; standalone pages remain available. Shared styles are harmonized. Migrations 19–22 and DS migration are required; production acceptance testing remains pending.
- Official DS assignments can be linked to member IDs through the existing save operation after checking the revision and stored names. Navigation loads legacy modules in a same-origin isolated frame; the menu and toolbar remain in place, with a standalone page fallback.
- Train draws, exclusions, statistics and histories, as well as the R4/R5 rotation, use member IDs. Historical nicknames are preserved and manual choices retain priority during normal generation.

## v2.0.9 — Absence management
- Members declare, edit and cancel absences or reduced activity without approval. R4/R5 can also act on a member’s behalf and consult a weekly or monthly schedule with search and history. Inclusive server dates, overlap warning, creator and last editor tracking, retained cancellations and secure access. Migration 18 required. No automatic changes to trains, DS or objectives.

## v2.0.8 — Korean language
- Korean is added as the 11th language for the public, member and administration interfaces, image exports, notification preferences and local tests, and both release histories. The ten existing languages and Arabic RTL are preserved. Server-sent push notifications in Korean remain to be verified.

## v2.0.7 — Member profile and performance
- My Performance no longer loads or displays train history, which remains available in My Trains and Administration. My Personal Profile groups nickname and birthday change requests in a section requiring R4/R5 approval, separate from account security. Forms, approvals and permissions are unchanged.
- Member administration: customizable Last activity column with sorting, date filtering, presence indicator and automatic refresh. Only one timestamp per account, updated at most every two minutes during actual use; no activity history. Migration 17 required.

## v2.0.6 — T1 power categories
- My T1 shows five encouraging categories, anonymous group distribution without individual ranks, the member’s own category and participation. Only active members’ powers updated less than 21 days ago are counted. Settings (R4/R5): four thresholds in millions, initially 10 / 20 / 35 / 50 M, editable without quotas, with validation, history and concurrent-edit protection. Personal 30-day progress uses the last available measurement at that date, if any. Migration 16: access through secured functions; other members’ individual powers remain private. DS pre-assignment still uses actual powers.

## v2.0.5 — T1 power and DS pre-assignment
- Members enter their own T1 power; authorized R4/R5 manage all active members’ powers. Dated history and a warning after 21 days. Desert Storm rank-based pre-assignment using strategy V1, editable P1/P2 preview without locks or automatic reuse of the previous plan, occupancy counts and confirmation before saving. T1 status filters, counts and sorting by nickname, power or date. T1 entry uses the 31.86 format with a visible M suffix and a clear example. The compact field embeds M to the right of the value.
- Clickable ST / local-time clock with a browser-saved preference; alert slots and event times follow ST/LT mode, with date-specific conversion and day-shift indications. Calendar dates, stored data and notification scheduling remain in server time. The top bar wraps without overlap and DS team composition adapts to available width without requiring horizontal scrolling.
- The mobile header keeps the menu and clock on the same row; Desert Storm controls are centered and aligned. The member area offers My Performance (Player, Alliance, VS History, Donation History), My Trains (personal history and upcoming assignments marked “Can be changed” and excluded from totals), and Patch Notes moved from Administration.
- Known limitation: the top bar can still occupy three rows at some intermediate widths; CSS consolidation is planned for a later release.
- My Personal Profile is moved into the member area; the empty Settings section is removed.

## v2.0.4 — Unified member and account management
- Manage accounts from the member record, with last sign-in and login/OCR aliases. R4/R5 promotion remains explicit; demotion preserves the account unless a manual restriction applies. Existing independent administrators can be linked manually without automatic merging.
- The member list is compact, with per-device saved column preferences and a side panel with three tabs (information, website account and trains). Filters and sorting remain available; permissions are unchanged.
- Denser member list on desktop and mobile, natural page scrolling, account-state filters and mobile sorting. Unknown grades are flagged without changing data or permissions.

## v2.0.3 — Responsive layout and sign-in
- Performance history and member rankings adapt to narrow screens; R4 rotation and sign-in forms are adjusted. Sign-in messages distinguish rejected credentials, attempt limits and technical errors without revealing whether an account exists.

## v2.0.2 — Account last sign-in
- Administrators can view and sort the last successful sign-in of member and administrator accounts. Uncreated accounts, never signed in and unavailable data are distinguished, with colors indicating age.

## v2.0.1 — Priority change requests
- Nickname and birthday requests appear at the top of member management; the panel opens automatically when requests are pending. In the member area, VS and donation tracking are renamed VS history and Donation history. In administration, the sections are now Schedule management, Member management and Website accounts.

## v2.0.0 — Unified community portal
- Shared navigation for visitors, members and administrators according to permissions; personal profile, the member’s own performance selected by default, day/month dates and birthday approval by another R4/R5. Server-configurable temporary password.

## v1.59.0 — Performance analysis
- Clearer reference weeks, consistent number formats and an audit log for goal corrections.
- Compare player and alliance performance, track dated targets and find evidence in a dedicated OCR archive. The Alliance table is streamlined and Serbian Latin is available.

## v1.58.7 — OCR import archives
- Captures upload during scanning and are attached when the ranking is confirmed. Donation and VS tracking can download the week’s sources.

## v1.58.6 — Player performance
- The Performance view brings together each member’s profile, Donations and VS rankings, and train history.
- Original OCR captures are archived privately and can be opened from Performance.

## v1.58.5 — Train legend
- A green check marks standard generation, and all three legend lines are aligned.

## v1.58.4 — Train generation
- A red outline and an exclamation mark highlight full schedule regeneration.

## v1.58.3 — R4 rotation deferral
- A manual assignment to a rank R1–R3 member defers the R4 turn. The legend explains which assignments each generation button keeps or replaces.
- The member list shows active filters and the result count.

## v1.58.2 — Manual Train assignments
- Standard generation preserves manual Train assignments. “Regenerate all” replaces ordinary manual assignments after confirmation.

## v1.58.1 — Administration access
- Fixed a redirect loop when opening administration on Netlify.

## v1.58.0 — Consolidation and long-term maintenance
- This release brings together the R4 rotation and optimized Train draw, secure Desert Storm sharing and release checks. Turnstile remains disabled.

## v1.57.64 — Security before release
- Desert Storm sharing uses secured functions and keeps valid links working. Sign-in can use Turnstile once Supabase Auth is configured.

## v1.57.63 — Train rules and release checks
- The draw fills as many eligible slots as possible. Birthdays defer the R4 rotation slot, and leap-day birthdays are observed on February 28 in non-leap years.

## v1.57.62 — Final technical fixes
- Fixed the administration clock, filled missing interface labels and tightened release checks.
- If rankings fail to load, the schedule returns to the last loaded week. Draws use only the previous week’s rankings.

## v1.57.61 — Technical consolidation
- Shared calendar-date calculation in the train module, documentation, checks and verified production packaging.

## v1.57.60 — Premium train artwork
- The Premium background now has a dedicated directory to accommodate future announcement styles.

## v1.57.59 — Stylesheet organization
- Stylesheets are grouped under /styles/. Unused images and the standalone train announcement demo were removed.

## v1.57.58 — Administration shortcut on the public site
- A lock next to the Theme button opens administration using the existing session and permissions.
- Scripts grouped by module. Netlify continues to redirect former administration URLs.

## v1.57.57 — Administration routes
- Administration pages are grouped under /admin/. Previous addresses redirect to the corresponding pages.

## v1.57.56 — Historical translations and train averages
- Corrected translations of older history entries. Manual sorting uses counts through Sunday and a minimum membership duration of one week.

## v1.57.55 — Release notes titles
- Corrected the title of the feature-based history in Czech and Arabic.

## v1.57.54 — Sorting in the manual train pickers
- For both trains, the Driver and VIP menus sort by weekly averages for each role, then by nickname. Members without a valid joining date appear after members with calculable averages. Both counters and automatic assignment are preserved.

## v1.57.53 — Multilingual release notes
- Both complete histories follow the selected language, with right-to-left display for Arabic and a French fallback if a translation is unavailable.

## v1.57.48 → v1.57.52 — Expansion of patch notes
- Extended the history to older archives, then organized it by feature.
- Consolidated timeline open by default; feature view available second.
- Resolved overlaps: each version belongs to a single chronological block.
- Simplified headings: only the last version of the cycle is displayed, with the detailed range visible when expanded.

## v1.57.45 → v1.57.47 — Train settings and usability
- Grouped R4 rotation and fairness into a collapsible block, closed by default.
- Automatic saving of valid values; removed Save buttons.
- Two columns on desktop, one on mobile; state stored locally.
- Aligned fields, headings and charts; overall average in the shared summary.

## v1.57.44 — Introduction of patch notes
- Created the Settings > Patch notes page and integrated the changelog into the site.

## v1.57.41 → v1.57.43 — Train protection and viewing
- Locked weeks S-2 and earlier; previous, current and future weeks remain editable. This weekly rule replaces the initial J+14 (day +14) delay.
- Lock icons and disabling of affected edits and generation; optional SQL protection distributed separately.
- Weekly assignment and monthly view independently collapsible, with local state persistence.

## v1.57.37 → v1.57.40 — Fairness and beneficiary selection
- Birthdays excluded from normal counters and restrictions; corrected conflicts and warnings.
- Weekend R2/R3 draw: 75% randomness and 25% fairness by default, based on the train shortfall per month of membership; configurable weighting.
- Separate Driver and VIP counters, context-sensitive sorting by role within priority groups, then alphabetical order.

## v1.57.31 → v1.57.36 — Train history and statistics
- Individual assignment origin (manual, automatic or unknown), stored in slot_origins.
- Former members excluded from the manual picker; inactive members remain available manually.
- Counters limited to the end of the current week, excluding future weeks.
- Collapsible statistics by joining month and membership duration, status and role filters; more reliable initialization.
- Translated statistics and theme picker into all nine languages.

## v1.57.28 → v1.57.30 — Member management usability
- Mobile details, Driver, VIP and total counters.
- Save indicator next to the nickname and simplified search.

## v1.57.23 → v1.57.27 — Premium poster
- Introduced the illustrated Premium style, style picker and demo page.
- Single illustrated background in 1024 × 1536 portrait format; optimized calendar and text.
- Adjusted the generation dialog and birthday mentions near the relevant day.

## v1.57.21 → v1.57.22 — Announcement of two daily trains
- Three-column calendar: day, train 1 and train 2; Driver and VIP stacked.
- Colors by day: pink Monday/Tuesday, cyan Wednesday, red Thursday/Friday, yellow Saturday/Sunday.

## v1.57.12 → v1.57.20 — Improved ranking OCR reliability
- Reconstructed donation blocks, consolidated observations, checked rank conflicts and recovered uncertain ranks.
- Adjusted score reading and diagnostics; details of v1.57.19 not isolated.

## v1.57.7 → v1.57.11 — Ranking tracking
- Median, targets and highlighted results; history display.

## v1.57.0 → v1.57.6 — OCR memory and diagnostics
- Recognition memory, reading grouped scores, diagnostics and score matching.

## v1.56 → v1.56.11 — VS/Donation tracking and OCR
- Separate tracking pages, manual selection, improved nickname and screenshot recognition.
- Desert Storm combat lists and position codes.

## v1.55 → v1.55.7 — Desert Storm map
- Quick assignment, position codes, legend, zoom and nomenclature; member rename handling in one variant.

## v1.51 → v1.54 — History and usability
- Activity history, restoration, difference display, undo deletion and adaptation of the member interface.

## v1.49 → v1.50 — Navigation
- Mobile menu and shared navigation; first available numbered baseline.

## Tactical V24 → V48 — Trains, navigation and OCR
- Multilingual announcements, automatic saving, birthdays, double trains, warnings, OCR import and ranking review.

## Tactical V2 → V22 — Tactical map
- Evolution of the legend, notes, composition and exports.

## Prototypes from 2–4 December 2026
- Member and train management, notifications, administration, themes and public then official Desert Storm.
