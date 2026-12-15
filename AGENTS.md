# Duoduo Studio · multi-agent development guide

Updated: 2026-12-15 | Phase 1 | Integration branch: studio/phase-1

## Mission and non-negotiable rules
- Product owner approves visual direction, scope and every production release. Coordinator owns integration.
- Production main and its root index.html are read-only during Phase 1. Baseline main commit a8a9feda3bbd5b73d5f28229300d9b1ee004af15; production index blob ac7bea2b312a4b6afc27e38bb83acedb3c9c701e. Re-check before each sprint; never reset or overwrite a newer owner commit.
- All implementation is isolated from live code and live data: preview/ on the studio branch, served locally or on a separate origin; no production Pages deploy, no main merge, no production credentials, SDK initialization, authentication, reads or writes. A URL path alone does not isolate browser storage.
- Repository is PUBLIC. Never commit children's personal details, account identifiers, exact credentials, private logs, private source assets without approval, or secrets. Use synthetic fixtures only.
- Preserve approved bunny identity, existing economy, inventory, growth, parental rules, sleep and usage limits. Verify current implementation before integration; no unapproved rule changes.
- Only edit assigned files; use a separate worktree/task branch for simultaneous edits. No destructive git operations, force pushes or automatic merge. If another agent owns the same file, stop and ask coordinator. On completion report changed paths, evidence, tests, risks and recommended next action.

## Team roles and ownership
| Role | Assigned scope | Required output |
| --- | --- | --- |
| Coordinator (root) | planning, review, integration, version baseline | task brief, conflict-free file ownership, integration diff, status; request release approval |
| character | approved character reference and expression, sprite/mesh pose and contact anchors | reference checks, six-action keyframes, clear identity invariants |
| scene | original living-room layout, furniture contact and foreground masks | normalized anchor map and occlusion checks, chair patch and prop alignment |
| gameplay | interaction flow and presentation state; no unapproved economic/parent changes | event/state contract, no duplicate consumption or reward, cancellation tests |
| frontend | preview implementation, animation state machine and render performance | isolated implementation, load/render metrics, code tests |
| cloud | synthetic save adapter and compatibility contract; never touch production service | fake RPC/fixtures only, isolated origin, network audit, idempotency tests |
| qa | independent regression and visual validation (read-only by default) | evidence-based P0/P1 report, block release on any P0 failure |

These are reusable role instructions; the coordinator must actually launch separate workers when the current runtime supports multi-agent tasks. If unavailable, execute sequentially and label honestly. The role table itself does not create permanent autonomous workers.

## Sprint protocol
1. Review current approved references, source revision and constraints. Start up to six specialist workers per sprint as needed. Read-only audits may run simultaneously.
2. Coordinator writes a small task contract with allowed files, dependency, input/output and acceptance. Workers use isolated worktrees; do not share writable files.
3. Character and scene supply anchors and approved assets; gameplay supplies transition contract; cloud supplies mock contract; frontend implements independently; QA reviews integrated preview. Only coordinator integrates into studio/phase-1.
4. Run tests and capture screenshots/video, network trace, performance and diff. Mark untested items explicitly. Owner reviews preview and approves any release separately. Never change production during a preview sprint.
5. Append decisions, open risks, evidence and next tasks to docs/studio-log.md as sprints proceed. No private data in logs.

## Phase 1 — living-room pilot
Baseline: current repository main is one large HTML (~14.47 MB), with inline assets and cloud RPC. The separately saved living-room Lite v8 reference (~2.31 MB) was independently inspected by specialist agents but is not in this repository. Before implementation recover the exact reference via the owner's saved files; do not replace it with the live index or upload its private contents without approval.

### Round 1 audit (completed, six specialist workers; read-only)
- Character: Lite uses three approved-looking WebP sit/stand/walk portraits and CPU mesh deformation; visible character is not a fully rendered skeletal 3D model. Preserve white plush lop ears, pink strawberry bow and dress. Avoid mirroring the bow to the opposite side. Confirm approved visual identity with owner.
- Scene: original 4:3 background with contact points, front layers and a chair patch; separate portrait/3D prop coordinates risk misalignment. Dining chair patch has stretched texture; visually validate composite before replacing. Preserve background and room composition.
- Gameplay: six interaction scenes — sofa, TV, dining table, kitchen, garden, stairs. Prioritize sofa sit/stand and dining contact. No new rewards, prices, levels or sleep changes. One owner for the current action, rapid clicks latest valid intent, cancellation cleanup.
- Frontend: opacity swap is not a true transition; canvas deformation and WebGL prop loop run concurrently. Use a single canonical normalized geometry (1448x1086 reference), pose controller, portrait renderer and visibility-aware render loop. Retain static fallback and reduced-motion support.
- Cloud: live app uses CloudBase RPC with authoritative state, request IDs and pending operations. Startup and focus/tick sync are active. Isolated living-room pilot needs no real SDK or persistence. Later integration tests use fake RPC at the cloud boundary, synthetic data and idempotent actions only.
- QA: verify six scenes, foreground layers and overlapping hotspot regions. Separate-origin preview, no true cloud requests, and unchanged root index are P0. iPad Safari performance and actual visual contact have not been verified.

### Next implementation queue (not yet completed)
P0 PREVIEW-01 (frontend + cloud, then QA): recover Lite v8 privately, create isolated test entry, enforce CSP connect-src 'none' and no external network or production storage access; verify synthetic-only data and static fallback. Do not upload private assets to this public repository without explicit approval.
P0 MOTION-01 (character + scene, then frontend): lock standard portraits; unify seat/foot/hand/prop anchors; sofa approach → align → settle → rest → exit. Maintain body/seat contact and natural low-amplitude breathing and blink. No full model redesign.
P0 MOTION-02 (scene + character): align chair sitting pose, hand/spoon/mouth, leg/seat/foreground. Repair chair-patch seam only if visual check confirms issue.
P1 FLOW-01 (gameplay + frontend): single cancellable idle→approach→align→interact→exit flow; no duplicate timers/animation/business actions; latest click wins; background/sleep/scene transitions cancel.
P1 PERF-01 (frontend): static-first rendering, decoded assets, shared coordinate transform, pause offscreen, reduce motion, measure cold load and frame timing.
P0 QA-01 (QA): run gates below, report evidence and remaining blockers. Do not label a visual or iPad test passed without actual execution.

## Definition of done
P0: production main untouched and root index blob unchanged; no true cloud API requests or production local/session storage usage; same approved character; correct seat/feet/props, no obvious clipping/interpenetration; no changes to existing production rewards, identity, limits or parental restrictions. Synthetic data only.
P1: all six interactions; rapid 20-click sequence and repeated scene switching; no residual props/masks, double loops or JS error; iPad Safari portrait and landscape and desktop, reduced-motion, WebGL-unavailable and weak/offline network checks. Measure first visible and interactive time and animation frame rate; document device and actual results, not guarantees.
Owner reviews approved character, visual polish and interaction. Delivery is a private isolated preview and a reviewable diff; production publish is out of scope until explicit approval.

## Current status
2026-12-15: six specialist audits completed in parallel; coordinator created this separate studio branch and recorded the initial collaboration plan. No game implementation changes, production deployments, live database access or true device testing have been performed yet.
