# IMPLEMENT: coffee-shop-quest

feature: coffee-shop-quest
design_doc_path: docs/designs/coffee-shop-quest.md
goldfish_path: docs/egm/coffee-shop-quest/GOLDFISH.md
goldfish_round_used: 7
human_review_gate: skipped-solo
start_date: 2026-12-17
status: in-progress
branch: impl/coffee-shop-quest
base: f483273
worktree: /tmp/go-to-ann-arbor-coffee-quest
implementer: solo

The user's explicit instruction and Goldfish's final solo disposition supersede the historical round-7 pending gate. check_gate.py returned CHECK-BY-HAND for that stale copy. Human review was skipped (solo mode); proceeding under the user's sole judgment. Elephant loaded README navigation, browser lifecycle/save/hot retention, storefront/category data, controller transport and collision paths, golf integration, and town clocks. The approved design alone governs behavior. Main working-tree README/PEANUTS edits are untouched.

## Phases

| Phase | Status | Commit / push |
|---|---|---|
| 1 Pure core, VM loader, three Node suites | done | cd20553; pushed |
| 2 Shop/terrain/controller integration | done | 53aabde; pushed |
| 3 Main adapters, clocks, lifecycle, input and guards | done | cc7f2e6; pushed |
| 4 UI/map/controller/touch/page/styles | done | 5d8fd09; pushed |
| 5 Three READMEs | done | a0819e7; pushed |

Build producers before consumers in the user's exact phase order. Commit and push after each phase; update this ledger in each commit. Only the design's 21 implementation files and process ledgers may change. No merge to main.

## Files touched

| path | change | status |
|---|---|---|
| Web/js/shop-hours.js | shared schedules and dual-clock math | done |
| Web/js/quest-profile.js | canonical saved wallet transactions | done |
| Web/js/drink-quests.js | definitions, catalog, geometry, draw | done |
| Web/js/quest-system.js | retained lifecycle and admission boundary | done |
| tests/quest-module-loader.mjs | restricted production VM loader | done |
| tests/quest-profile.test.mjs | profile fault and transaction tests | done |
| tests/quest-system.test.mjs | lifecycle and deadline tests | done |
| tests/drink-quests.test.mjs | source, schedule, geometry tests | done |
| Web/js/shop-types.js | schedule wrapper/frontage/generation | done |
| Web/js/terrain.js | grid/streamed-ground readiness | done |
| Web/js/controllers.js | policy/placement/read-only local queries | done |
| Web/js/main.js | compose adapters and guard all action paths | done |
| Web/js/quest-ui.js | presentation/modal/markers | done |
| Web/js/city-map.js | dynamic cells/modal/teleport guards | done |
| Web/js/gamepad-controls.js | quest focus and ownership | done |
| Web/js/touch-controls.js | scoped action suppression | done |
| Web/index.html | quest markup | done |
| Web/css/style.css | quest HUD styles | done |
| Web/js/README.md | module ownership | done |
| Web/README.md | page controls/persistence | done |
| README.md | developer navigation | done |

## Exported API and adapter contracts

Pending implementation; document signatures and plain retained state here as each module lands.

## Open questions and drift

None identified. Rendered entrances, verified spawn coordinates, host and gameplay checks remain unobserved acceptance tasks, not design ambiguities. No audit observations have been added.

## Verification

- Gate: check_gate.py => CHECK-BY-HAND (historical pending copy); resolved by final solo disposition and user's explicit current instruction. No gate document changed.
- Environment: Node v23.7.0.
- Initial worktree: clean, base f483273; branch impl/coffee-shop-quest.
- Running-game acceptance: outstanding; nothing observed.

## Phase 1 API (production exports)

All pure functions import only other allow-listed pure modules. Return values crossing VM realms are compared after JSON conversion in tests.

- `shop-hours.js`: `HOURS` (category → [open, close, ramp hours]), `PRESETS` (midday 12.5, golden 18.75, twilight 20.5, midnight .25); `categoryShare(category,hour) → number|NaN`; `businessThreshold(biz) → number|NaN`; `isOpen(category,biz,hour) → boolean`; `openInterval(category,biz) → {start,end}|null` in unwrapped local hours; `fullWindowOpen(category,biz,projection) → boolean`. Projection is `{kind:'fixed',reliable,hour}` or `{kind:'dated',reliable,segments:[{startEpochMs,endEpochMs,startHour,endHour}]}`. Closing exactly at end is refused. `worldHour(preset,epochMs,townTime,cache={}) → hour`; cache holds minute/hour. `projectWorld(preset,epochMs,durationMs,townTime) → projection`, bisects timezone changes to 1 ms. `createElapsedState({epochMs,performanceMs,timeOrigin}) → {epochOrigin,performanceOrigin,timeOrigin,lastPerformance,bias,elapsedMs,fault}`; `sampleElapsed(state,sample) → {healthy,elapsedMs,epochMs,reason?}` mutates retained plain state. Fault is `clock_changed`; creation/capability errors are `clock_unavailable`.
- `quest-profile.js`: constants `PROFILE_VERSION`, `QUEST_IDS`, `PHASES`, `REASONS`; `normalizeName(name) → normalized string`; `parseDestinationId(id) → {category,normalizedName,x,z}|null`; `runIdentity(counter) → canonical string`; `canonicalRecord(record) → ordered record`; `validateRecord(record) → {ok,record? ,reason?}`; `initialRecord() → record`; replacement builders `startRecord(record,questId,startPreset)`, `activateRecord(record,targetIds)`, `unlockRecord(record,deadlineEpochMs)`, `purchaseRecord(record,destinationId,rules?)`, `failureRecord(record,reason,penaltyCents=0) → record`. Invalid transitions throw. `createProfileStore({readRaw,writeRecord},state={}) → {state,initialize,read,compare,prepare,persist,commit,retry,record,fault}`. `readRaw() → string|null` or throws; `writeRecord(record) → true|false` or throws, with false/throw guaranteeing no mutation. `prepare(replacement,{retry=false,allowed:rawStrings=[]}={}) → {ok,record,expected}|{ok:false,reason}`, doing validation/read comparison before admission; `persist(prepared)` performs only the immediate synchronous write/acknowledgement. `commit(replacement,options)` composes them. `retry(pendingFailure=null)` never replays purchase replacements. Methods return `{ok,record?,reason?}`; `read/compare` also include raw. Retained state is `{record?,fault?}`. Fault reasons: storage_read, storage_write, unsupported_adapter, malformed_json, unsupported_version, invalid_record, unexpected_absence, storage_conflict. Durable phases: preparing, active, succeeded, failed; reasons: success, timeout, abandoned, left, preparation_timeout, unsafe_spawn, preparation_failed, destination_unavailable, clock_changed. Exact profile/attempt fields follow the design, with no extra saved fields.
- `drink-quests.js`: `SOURCE_MANIFEST` (exact approved 78 rows), empty `GROUP_OVERRIDES`, `RULES`, `DEFINITIONS`; `inPeriod(period,hour) → boolean`; `destinationId({category,name,x,z}) → canonical string`; `sourceInventory(signs,rawTypes,{pinned=true}={}) → {status,sources,manifest?,reason?}` accepts the actual packed seven-value GEO sign rows; `groupSources(sources,{separateBranches=(a,b)=>false}={}) → {groups,collisions:category[]}`; groups include id, canonical source fields and members. `inRadius(group,rules=RULES) → boolean`; `searchCell(point,rules) → {id,x,z,size}`; `areaLabel(point,{neighborhoodAt,historicDistrictAt,nearestRoads}) → string`; `doorway(bay) → {x,y,z}`; `resolveEntrance(group,frontages,local,labels={},rules) → resolved entry|{status,id?,members?,reason?}`; `buildCatalog(inventory,frontages,local,labels,rules) → {cafe,bar}`, each `{status,entries,inspection}` (pending/invalid prerequisite returns a status envelope); `shortestTour(spawn,targets) → metres`; `timeLimit(tourMetres,rules) → seconds`; `drawTargets(entries,spawn,random,projectionForDuration,rules) → {ok,targets,durationSeconds,rounds}|{ok:false,reason,message}`; `entranceContinuous(frozen,current,tolerance=.01) → boolean`; `purchaseEligible(entry,player,local,hour,rules) → {ok,reason?}`; `reachShapeBlocked(from,to,shape,margin=.05) → boolean`; `spawnCandidates(roads,sidewalkBand=4.6,rules) → [{x,z,d2,heading}]`.
- Drink adapter shapes: frontages `{sign,own,category,biz,x,z,width,ux,uz,nx,nz,baseY,polygon,record,doorLeft}`. Resolved entries retain group identity/members plus `status:'ready',interactionSignId,biz,category,bay,door,standing,nx,nz,polygon,cell,area,offset`. Local adapter `{ready,reason?,exteriorGroundAt(x,z,referenceY)→{ready,height},personSpaceClear(position,{structural?,rules})→boolean,reachClear(from,to,{structural?,ignore?,rules})→boolean}`. Player purchase shape `{mode,x,y,z,floorHeight,grounded,jumping,jumpPrep,swimming,riding,bus,sitting,swing,fall,ragdoll,chute}`. Shapes are polygon prisms `{polygon,minY,maxY}` or AABB/OBB `{x,z,hx,hz,yaw|cos/sin,minY,maxY}` / `{minX,maxX,minZ,maxZ,minY,maxY}`. Label helpers return names/objects with name; roads use distance/dist. Catalog states ready, catalog_loading, catalog_fault, excluded; local states local_loading/local_fault. Door defects: invalid_owned_frontage, no_clear_exterior_point, no_owned_frontage; metadata faults source_shape/source_manifest/opening_identity_conflict.
- `quest-system.js`: `SESSION_PHASES`, `FAILURE_ORDER`; `createQuestManager({profile,clock,random,environment,definitions=DEFINITIONS,log,notice},session={}) → manager`. Manager API: `state()`, `availability(questId)→{available,reason?,hour?,preset?,warning?,count?}`, `start(questId)→{ok,runId?,reason?}`, async `prepare()`, `tick()`, `purchase(destinationId)→{ok,success?,reason?}`, `recover()`, `retrySaving()`, `abandon()`, `pageHide()`, `may(action)→boolean`, `subscribe(fn)→unsubscribe`, `reattach()`, `invalidate()`, `remainingSeconds()→nonnegative integer`, plus plain `session`. Runtime phases preparing_location, targets_chosen, activation_committed, certifying, playing, terminal. Clock `{sample()→{healthy,elapsedMs,epochMs,hour,preset},probe()→current capability sample,reset(),project(sample,durationMs)→projection}`. Environment `{activity()→reason|null,catalog(category)→{status,entries,generation},catalogGeneration(category)→generation,prepareLocation(session,{runId,bindingGeneration,current})→Promise<{ok,position?,reason?}>,renderLocked(session,current)→Promise,validatePlacement(session)→boolean,certify(session,current)→Promise<{ok}>,validatePurchase(target,rules)→{ok,reason?},cleanup(),savePosition()}`. Random `()→[0,1)`; production must quantize to 24 bits. All async mutation must check `current()`; session retains rules, runId/questId, startPreset, phase, preparationExpiry/deadline, unlocked, targets/durationSeconds, chosenSpawn, initialPlacementDone/finalPlacementUsed, bindingGeneration, pendingFailure, reason, catalogLoading, recoveryNotice. No retained adapters/closures.
- `tests/quest-module-loader.mjs`: `createQuestModuleLoader() → async load(name)→production namespace`; `loadQuestModule` shared instance. vm.SourceTextModule cache is absolute-URL keyed; only four core modules and building-collision/town-clock/city-geodata may load.

## Phase 1 verification

- `node --experimental-vm-modules --test tests/quest-profile.test.mjs tests/quest-system.test.mjs tests/drink-quests.test.mjs`: pass (3 files; direct runs exercise 30 subtests: 8 profile, 10 lifecycle, 12 drink/clock/geometry). Node runner reports file totals in this host; direct per-file runs were inspected.
- First run exposed packed GEO signs (seven scalar values per row); corrected decoder, preserving original inputs/hash. A VM cross-realm assertion was corrected by serializing the outer array. No design change needed.
- Per-file `node --input-type=module --check` for all eight added modules/tests: pass.
- `sh Assets/Tools/check-js.sh`: output inspected, `checked`, no FAILED/syntax errors.
- `git diff --check`: pass.
- Source assertions: 761 classifications, 78-entry manifest and digest, all expected 38 cafe/23 bar group memberships, 39/23 raw in-radius signs, independent address triple.
- Rendered gameplay/endpoint controller clearance/GPU arithmetic qualification: not run; outstanding. Fixture passes are not integration evidence.

## Phase 2 API and verification

- `shop-types.js`: existing `shopOpenShares(hour)→number[]` now maps the pure schedule. New `shopGeneration()→integer`, `shopTypesReady()→boolean`, `shopFrontages()→descriptor[]`. Descriptors are copied read-only views `{sign,own,category,biz,x,z,width,ux,uz,nx,nz,baseY,doorLeft,polygon,record,generation}`; `baseY` is rendered ground + .23, outward is (-uz,ux), door arithmetic stays in drink-quests. Generation advances on types/beginShopBays/bay construction. No bay-allocation algorithm changed.
- `terrain.js`: `terrainGridReady()→boolean`, `terrainGeneration()→integer`; `inspectGroundReadiness(x,z,radius=0,captured=null)→{ready,status,reason?,entries?}` with entry `{layer,k,generation,status,reason?}`, status queued/built/placed/valid-empty/failed. `prepareGroundAt(x,z,{radius=40,current=()=>true}={})→Promise<{ok,ready?,status?,reason?,entries?,generation?,error?}>`. Captures immutable tile/layer requirements from retained source-key sets; serializes against in-flight ordinary builds, flushes only required placements, validates scene attachment and generation, cancels polling independent of shared work. Reasons include height_grid, missing_source, cache_miss, exhausted_cache_misses, build_error, layer_replaced_or_detached, cancelled, cancelled_or_replaced, ground_build_failed. Ordinary streaming budgets remain intact.
- `controllers.js` manager methods: `setActionPolicy(fn|null)`, `actionAllowed(action,details={})→boolean`; callback must return true to allow, absent means unrestricted. Guarded transport methods return false before side effects. `restoreActiveTo(x,z,heading,savedAltitude,authorize)→existing destination|false` requires immediate `authorize()===true`; ordinary `teleportActiveTo` stays guarded. `placeQuestPerson({x,y,z},heading,authorize)→boolean` validates endpoint, releases transport, clears incapacity/motion, places person exactly; no distant fallback. `exteriorBaseHeight(x,z,mode='person',referenceY)→height` factors the existing bridge/base branch. `exteriorGroundAt(x,z,referenceY)→{ready,height?}` excludes activity/roof supports. `readPersonFloor(x,z,feetY)→height` freshly scans current roof candidates without changing standing cache. `localObstacleSnapshot(x,z,radius=6,{structural=false,extra=[]}={})→shape[]` scans current colliders and read-only own vehicle/trailer, loose launched boats and current train solids; ignores parked/temporary bodies for structural scans. `personSpaceClear(position,{structural=false,extra=[],rules={personRadius:.48,personHeight:1.9},snapshot=null}={})→boolean` uses actual buildingContact/collisionBody predicates and current vertical intervals; support below feet is permitted. `questPlayerState()→purchase player shape` uses actual current physical/transport/incapacity state and freshly computed floor height.
- Syntax checks for all three changed modules: pass. `sh Assets/Tools/check-js.sh`: inspected, checked/no FAILED. `git diff --check`: pass. Focused three-file suite rerun: pass.
- Runtime terrain queued/empty/missing/replacement cases, actual guarded train/bus/vehicle calls, and endpoint clearance extraction: outstanding, not claimed from syntax or pure tests.

## Commit / remote state

- Phase 1 committed `cd20553` (pure core and tests).
- Phase 1 push was rejected by automatic approval review: source payload to external origin requires explicit destination/payload approval despite user's general phase-push instruction. Asked asynchronously for approval to push implementation source/tests/ledger to git@github.com:Ruchiraangad/go-to-ann-arbor.git, impl/coffee-shop-quest, after each phase. Approval remains pending; do not bypass the rejection. Local independent implementation continues.

## Phase 3 wiring and verification

- main's first import remains lamp-game; obtains its existing 24-bit `random`. `questSessionV1` is a lasting plain keep with stable zero-dependency factory. It owns profileState, run, clock and positionSaveError; rebuilt closures/adapters are outside it. New-page recovery runs only on first initialization. Disposal invalidates bindings and removes quest lifecycle listeners/UI; hot reattachment preserves original rules/expiry/targets/placement flags/deadline.
- World/elapsed/storage adapter shapes are those recorded under phase 1. Host reads explicitly use Date.now/performance.now/timeOrigin and the exact raw `lamp.save.questProfile` key; writes go through save('questProfile'). This deliberate runtime exception is in the approved design. Preview per-play persistence is explicitly unsupported; no automatic preview detection or different wallet key added.
- Time application split: requestTimePreset guards manual [data-time] and reset; refreshSelectedTime handles boot/weather/60-second Now; restoreTimePreset handles snapshot/hot restoration. All former selectTime sites mapped, no selectTime calls remain. Every Now frame sends shared subminute worldHour to setShopHour; whole-minute Intl cache retained within binding.
- Main environment supplies canonical source inventory, category-specific frontage catalogs and inspection logs, broad label helpers, structural versus temporary collider snapshots, read-only traffic heights/shapes, ground/house readiness, ordered .5 m bounded sidewalk scan, dedicated initial placement, locked rendered frame and final-placement/certification checks. Remote resolution uses persistent colliders/height grid; local queries include current attached ground and current temporary bodies. Highway/far-arterial fleets do not expose on-foot collision tests, so only near traffic's cars/buses (including pursuit units) are included. Existing house hook is driven through its cadence and pending async mailbox work is awaited.
- Main action guards precede selectMode, travelBy, goToStart, resetGame, getInOrOut, startInHelicopter, teleportTo, toFishingSpot, landmark click, manual time, flyover, split activation/join/show, and quality reload side effects. Quests get first world-owned interaction priority, with no transport fallback while restricted. Modal/preparation ownership suspends input. Primary View remains toolbar in single view with two controllers; secondary View may enable split only when policy allows; either View can exit existing split.
- Player position saves check false/throw independently, retain/report error and retry latest position on existing triggers/focus return; no financial compensation/replay. Pagehide checks manager failure precedence and saves position; focus/visibility check expiry without leaving; storage events validate expected record. Snapshot adds only quest binding identity, never wallet authority.
- Phase 3 syntax check: pass. Focused three-file tests: pass. `sh Assets/Tools/check-js.sh`: inspected, checked/no FAILED. `git diff --check`: pass.
- Phase 4 will supply imported quest-ui.js and map/gamepad/touch APIs. The intermediate phase-3 commit is not a runnable complete UI feature. No running-game results claimed; no Chromium/Chrome executable or browser automation tool found in this environment so far.
- Push approval remains pending; local commits continue. Phase 2 commit: 53aabde.

## Phase 4 API and verification

- `quest-ui.js`: `createQuestUI(deps)→{open,close,refresh,update,dispose}`. deps includes manager, scene, `player()→position`, `worldInputOwned()`, ordinaryOpener/mapOpener elements, closePopovers, setInputOwner/getInputOwner, map, `requestStart(id)→result`, `purchaseTarget()→entry|null`, requestPurchase, `markerValid(target)→boolean`, `positionError()→string|null`. UI owns/removes listeners/subscription, original inert state, modal/focus restoration, three shared-geometry/material markers. Manager remains authoritative. Semantic click is the sole touch purchase listener. Updates coarse cell revisions on target/progress changes and announces transitions/60/30/10 seconds rather than every animation frame.
- `city-map.js`: constructor gains `canTeleport()→boolean` and `ownsInput()→boolean` predicates, defaults true; exposes questOpener; `setQuestCells(cells,revision)` accepts `{id,label,name,category,cell:{id,x,z,size}}[]`; `suspendQuestModal()→{modal,inert}`; `restoreQuestModal(token)`; `drawQuestCells(ctx,MapView)` is a dynamic pass above cached geography on full map/minimap. goTo/goToSearch/teleportAt refuse before closing/route/teleport effects; deferred address intents are suppressed while restricted. Keyboard/controller paths honor suspension; hints no longer offer forbidden teleport. Release marks disposed and stops quest repaint timers.
- `gamepad-controls.js`: callbacks add `ownsWorldInput()`, `questPanel()`, `onQuestBack()`. Quest panel gets first navigation/activation/Back; View includes independent Quests button in ordinary toolbar and map-contained controls under map ownership. Existing reset suppresses held buttons; adds held-axis release suppression. World input consults shared ownership before interaction/movement/camera callbacks. Main's two-controller View routing remains in phase 3.
- `touch-controls.js`: `setQuestSuppressed(boolean)` hides/disables the ordinary contextual transport button and prevents pointerdown callback, independent of movement controls; main restores it at terminal cleanup. Quest UI purchase button is click-only.
- Page/styles: independent Quests/wallet/status and immediate Abandon; map-contained opener/Abandon; two cards, explicit Retry saving, accessible single dialog, A/B/C rows, result/status, cup button/sprite. Toolbar/panel remain outside clean-view containers, above map (90) and below loading (100). Narrow layout/safe areas included.
- Main corrections within the approved scope: every native open popover is dismissed; live marker readiness callback supplied; key tracking registered before dialog capture so dismissing Escape is suppressed until release; clock read failures cannot throw out of the contextual target query or storefront refresh. These finish the phase-4 ownership contract.
- Focused test command: pass. Syntax checks on quest-ui/city-map/gamepad-controls/touch-controls/main: pass. `sh Assets/Tools/check-js.sh`: output inspected, checked/no FAILED. `git diff --check`: pass.
- Temporary Playwright 1.66.1 and Chromium 161.0.8219.4 installed outside repository. Local HTTP server :8765 and /tmp/coffee-browser.cjs currently exercise real full-tier loading under WebGL 2 / ANGLE SwiftShader on Linux. Browser harness/log/screenshot remain /tmp artifacts. No successful gameplay result yet; no audit claim added.
- Phase 3 commit: cc7f2e6. Push approval still pending.

## Open design question Q1 (2026-12-17)

- type: wrong-mechanism / source-field semantics
- Source inspection: traffic.js `claim(v)` sets `v.claimed=true` while accounting for intersection occupancy; takeCar uses `v.held` for player possession. collideWithPlayer iterates active edge vehicles without excluding intersection claims.
- Design says main supplies active, unclaimed moving vehicles. Current scoped implementation follows the literal `v.claimed` exclusion, but this can omit junction traffic from quest clearance. Release is blocked pending resolution.
- Proposed clarification: include active junction-claimed vehicles; exclude player-held bodies (`v.held`) that the controller's own-body snapshots already represent. User was asked asynchronously; no amendment or behavior change has been made while pending.
- resolved: explicit user approval in conversation; clarification recorded in docs/designs/coffee-shop-quest.md on 2026-12-18. Active intersection-claimed vehicles participate; player-held vehicles are excluded.

## Phase 5 documentation and checks

- README.md preserves running instructions/credits and adds developer links to browser/module navigation, design and ledger.
- Web/README.md and Web/js/README.md are absent in the design branch checkout, so created concise navigation and quest ownership/control/persistence/clock/test entries as explicitly permitted by the design. Main worktree's uncommitted versions remain untouched.
- No JavaScript changed in this phase; phase-4 changed modules already passed stdin syntax checks. `sh Assets/Tools/check-js.sh`: inspected, checked/no FAILED. `git diff --check`: pass.
- Phase 4 commit: 5d8fd09. Browser currently reached compiled full-tier city and emitted the 61-group catalog inspection output under Chromium 161.0.8219.4 / SwiftShader; still awaiting first rendered frame. No rendered acceptance pass recorded. Push and Q1 approvals still pending.

## Current handoff state — 2026-12-18

The user explicitly approved all implementation source/tests/ledger phase pushes to git@github.com:Ruchiraangad/go-to-ann-arbor.git, impl/coffee-shop-quest. All five phase commits were pushed sequentially (table above). The earlier automatic egress rejection is resolved by that approval. No merge. Q1 is resolved by the same user's explicit approval; main now includes intersection-claimed traffic, excludes v.held bodies, and snapshots traffic trailers from actual readTrailerBody geometry (hitch + yaw × spec.mid, spec.halfW/halfL/top).

An automatic approval-review usage-limit failure prevented the follow-up commit on Dec 17. The next environment reset removed /tmp/worktree and browser logs/harness. The branch's five commits survived locally and on origin. On Dec 18, the dead worktree registration was pruned and the existing branch restored at the same path, without touching the main working tree's README/PEANUTS files. Uncommitted follow-up fixes were reconstructed from this conversation and verified again. Do not rely on /tmp files surviving a reset; persist findings in each commit.

Restored follow-up fixes: clock reset failure refuses Start without writing; cold recovery with unreadable clock fails free as clock_changed; initial subscriber exceptions cannot interrupt lifecycle; terminal cleanup clears/suppresses held keyboard/controller/touch actions even if input owner stays world; VM loader caches pending module promises by absolute URL. Exports/signatures remain as documented above. Expanded production-function tests cover these paths, save crossing preparation expiry, frozen hot rules, raw storage reread reaching closure/deadline, actual purchase body/floor/range/reach predicates, representative 3D continuity, exact 2,000 ms clock tolerance, rejection draw consumption and shape boundaries.

Verification after restoring these fixes:

- `node --experimental-vm-modules --test tests/quest-profile.test.mjs tests/quest-system.test.mjs tests/drink-quests.test.mjs`: pass (3 files; 41 subtests: 8 profile, 16 lifecycle, 17 drink/geometry/clock).
- Stdin module syntax checks on main, quest-system, VM loader, system tests and drink tests: pass.
- `sh Assets/Tools/check-js.sh`: inspected, checked/no FAILED.
- `git diff --check`: pass.

Observed browser results from Dec 17 are recorded in the audit now. Actual full-tier initial render/loading-overlay dismissal and $1,000.00 wallet were observed on Chromium 161.0.8219.4 / Playwright 1.66.1, WebGL 2 via ANGLE SwiftShader on Linux WSL2. Production catalog output covered all 61 groups: 31 cafe ready/7 excluded, 19 bar ready/4 excluded. This is query evidence, not visual proof of every door. Software warm-up took ~79 s; screenshot/font and subsequent 15-second UI-click timeouts prevented gameplay acceptance. No verified safe spawn, successful Start, purchase, guard, or walking-trio result exists. Original /tmp logs and full coordinate inventory were lost at reset; do not invent coordinates. Browser binaries/Playwright package remain in /home/angad/.cache and .npm. Recreate a smaller streaming-tier browser harness with longer action timeouts and durable observations.

## Next work

1. Continue actual browser acceptance and scoped fixes; tests do not establish rendered correctness. Use a temporary localhost server/harness; consider a small viewport and `?tier=phone` for software rendering, then retest full/light tiers. Record setup/expected/observed/pass/fail in audit and this ledger.
2. Verify bounded safe spawn (record actual coordinates/heading), all 38/23 group doors and exclusions on both tiers, activation/unlock, purchase/money transactions, transport/time guards, modal/controller/touch ownership, streaming readiness, actual hot edits, GPU precision, and required highest-D/barrier walking trios. Full design checklist remains the release gate.
3. Keep all code within the 21 enumerated paths. Any additional mismatch needing another owner is an open amendment, not an implementation edit.
4. Commit and push scoped fixes with this ledger updated in every commit. Do not mark complete until required acceptance passes. Hand off to user-invoked /mean-review when complete; do not run that skill here.

## Streaming acceptance and ownership correction — 2026-12-18

- Follow-up fixes/approved Q1 committed and pushed: 6b883b8.
- Actual streaming browser UI Start passed: panel opened by mouse; keyboard F did not interact while panel owned input; Midday Coffee card enabled and Bar disabled; Coffee Start showed immediate preparation/free Abandon; production readiness reached 11 placed/1 valid-empty required layers; active run unlocked with D=240 after 23.0075 elapsed seconds. Initial mode car became grounded person. Balance remained 100000 cents.
- Verified observed spawn on phone streaming tier: (616.5,39.473697916666666,106), northbound heading -3.122797874467245, 18.5 m from address anchor. Inspected actual screenshot: exterior west-side sidewalk, timer 3:59, 0/3, coarse A/B/C regions and paid Abandon. Exact setup/result matrix and all 61 production-query inventory rows recorded in audit. Full-tier spawn/all-entrance visual acceptance still outstanding.
- Harness exposed read-only references via an HTTP response injection before game registration. No repository-only debug API added. Temporary host exited at its 15-minute timer before guard/purchase follow-up; ECONNREFUSED is not a gameplay result. No purchase/guard pass claimed yet.
- Source inspection found terminal cleanup could set world/map owner while the quest panel remained open. main now preserves quest ownership through terminal cleanup and leaves ordinary touch action suppressed until the modal closes. This is a scoped correction to the existing single-owner contract. New browser run must verify abandonment/timeout while the panel remains open.

## Browser transaction batch and interval cache — 2026-12-18

- 7fbffde browser batch passed actual guard wiring (setMode/teleport/enter/bus/direct boardTrain/resumeTrain/manual time): all false before strip/restore/claim, no position/mode/preset/profile mutation. Nested map/panel ownership and ordered Escape passed with focus restored to map opener.
- Actual keyboard F at six controlled endpoint fixtures completed Coffee and Bar with balances 100000→99500→99000→103500→103000→102500→107000. Repeated objective requests refused, with exact raw/acknowledged-record agreement. These fixture placements are explicitly not walking-route evidence.
- Active panel abandonment charged 500 exactly once, preserved owner quest, and F stayed suppressed after cleanup. Failed terminal Storage.setItem injection (no mutation) left committed balance 106500, pending failure 106000, travel policy released, modal owner quest. Real Retry saving button persisted exact failure at 106000. Final screenshot inspected: wallet $1060, terminal notice, no active guidance in clean view. Full setup/result matrix and six purchased entrance coordinates in audit.
- Completed the design's 1 Hz opening-window cache: main computes representative business intervals once per selected preset / Detroit date / catalog revision. World projection includes optional `intervals: Map<category:biz,{start,end}|null>`; pure fullWindowOpen uses those supplied schedule inputs, falling back to calculation for fixture/other callers. Cache is rebuilt with adapters after edits, not retained as authority. Public helper signatures otherwise unchanged.
- New cache test adds one drink subtest (42 total: 8 profile, 16 lifecycle, 18 drink). All focused tests pass. Stdin syntax checks main/shop-hours/drink tests pass. check-js inspected: checked/no FAILED. diff --check pass. The inventory test now parses only the audit's Expected in-radius groups section; added observed-result tables no longer masquerade as fixture rows.
- Remaining release gates: actual full/light entrances and spawn, all-door local cases, two-controller/touch input, browser clock/storage interruption and recovery, terrain fault/replacement cases, actual Lamp edits, CPU/GPU transition bound and required highest-D/barrier walking trios. Software 1–2 FPS cannot qualify route pacing; accelerated desktop evidence is outstanding. Do not mark complete or release-qualified yet.

## Boot-time preset correction — 2026-12-18

Browser initial-state inspection exposed a time-split regression: automatic refresh read lighting's initial golden default before the ordinary boot request selected Now. main now owns selectedTimePreset initialized to now, applies it through the shared helper, and uses it for automatic refresh; manual requests and authorized restoration update it through that helper. Retained unfinished quest presets still take precedence during hot restoration. This restores the design's explicit boot-Now call-site mapping without changing fixed business hours.

A fresh actual streaming browser run observed preset now, wallet 100000 and no storage fault at boot on the updated source, also exercising the new opening-interval cache without initialization errors. Its GPU arithmetic / virtual two-controller / semantic touch / clock / cold-recovery batch is still running; no further result is claimed yet. Previous transaction batch source/results are at 7fbffde; interval cache and durable transaction audit committed/pushed as 33c2e28.

The running follow-up batch has also observed primary View focusing quest-open with two virtual Gamepad API controllers connected, split false and viewIsSplit false before Start. An isolated highp WebGL 2 GPU evaluation of the exact named-business `step(fract(biz*0.6180339),share-.001)` predicate matched production CPU checks for 38,152 samples (business numbers 2–252, 19 categories, four fixed presets and both sides of each transition at ±250 ms), with zero mismatches. This preliminary transform-feedback evaluation used the vertex stage; a fragment-stage check is still needed before claiming the actual storefront shader arithmetic bound. The backend was Chromium WebGL 2 / ANGLE SwiftShader. Other ongoing batch results remain pending.

## Input batch progress and validation hardening — 2026-12-18

The running browser batch on the boot-Now/cache source observed two virtual Gamepad API controllers: primary View focused quest-open before Start; A opened the panel with owner quest/focus Close; Back closed it. Secondary View during an active run kept split false and viewIsSplit false. The next primary View toggled out of an already-focused toolbar (focus became body), so that observation is not counted as a fresh active-play toolbar-access test. A fresh mid-run connection/access scenario remains to run.

Actual semantic touch tap at a controlled valid endpoint reduced balance from 100000 to 99500 and added exactly one purchased objective. The production main dual-clock adapter consumed an injected ~9999.9 ms forward Date jump, then ended the run on rollback with clock_changed and penalty 0. A fresh explicit Start succeeded with the same 99500 balance. Actual reload recovery scenarios are in progress; do not infer their outcome yet.

Additional scoped corrections: quest-ui announces crossed 60/30/10 thresholds using the actual current remaining seconds even when a stalled frame skipped the exact integer, once per run/threshold. drink-quests validates all owned frontage metadata before choosing a representative, so reordered inputs cannot hide conflicting business/category identities or conflicting door ownership; different grouped source members may still have distinct business numbers as designed. Fault/loading inspection records now include destination and source IDs, and main logs source-manifest faults explicitly. Added a production fixture for conflict-before-selection and reordered valid representative preference. New refusal reason: ownership_conflict (catalog_fault); same-source business/category conflicts use existing opening_identity_conflict. No change to bay allocation.

## Follow-up batch completed / current blockers — 2026-12-18

- Boot-Now fix committed and pushed as 795be41. The virtual-controller / actual semantic-touch / production-clock batch completed. Touch bought exactly one drink (100000→99500); forward wall jump consumed ~9999.9 ms; rollback failed clock_changed free; fresh Start retained 99500. Reload left an active-deadline attempt failed left at 99000 with penalty 500; preparing/no-deadline reload failed left free at 99000. Setup and limitations are in the audit. Pagehide suppression was not conclusively isolated, so genuine no-handler startup recovery is still outstanding.
- Before Start, primary View with two virtual controllers reached quest-open, A opened the panel, Back closed it. Secondary View during play did not split. Fresh primary View from world after a controller connects mid-run still needs a dedicated setup; prior active View observation was a normal toggle out of already-focused toolbar.
- Added cross-group duplicate-owned-frontage detection, with affected-category fault and explicit group/source IDs; other category remains independent. Added a fixture for this case. Conflicting metadata cannot be hidden by representative ordering; builder allocation itself remains untouched.
- Focused tests pass (44 total: 8 profile, 16 lifecycle, 20 drink). Changed modules/tests pass stdin syntax; check-js inspected, checked/no FAILED; diff --check pass. Timer threshold-crossing and new ownership checks still need their fresh-browser regression.
- Physical GPU is available to escalated host processes (RTX 3060 Laptop GPU, 617.14, 6144 MiB), but three headless backend probes used SwiftShader/llvmpipe. Investigate WSLg OpenGL before declaring accelerated route qualification unavailable. No physical-controller/device or route-time claim has been added.

## Accelerated browser batch / dated unlock certificate — 2026-12-18

- a9440d8 is committed and pushed. A fresh browser batch runs the same production code with temporary HTTP inspection references, not checked-in debug exports. WSLg headed Chromium 161.0.8219.4 / Playwright 1.66.1, Linux WSL2, WebGL 2 renderer ANGLE (Microsoft Corporation, D3D12 (NVIDIA GeForce RTX 3060 Laptop GPU), OpenGL 4.6), 960×720, touch enabled; keyboard/mouse, semantic touch and two virtual standard Gamepad API controllers. Both full and phone tiers are being swept. Hardware acceleration works with WSLg X11, ANGLE gl, Mesa d3d12, software rasterizer disabled.
- Fragment-stage GPU qualification passed: exact production named-business predicate rendered/read back for 38,152 samples, 251 business numbers, 19 categories, four fixed presets and ±250 ms around all transitions: zero mismatches. Actual compiled storefront fragment shaders also inspected: highp, same fract/step/-.001 formula. Fragment highp precision 23, exponent range ±127. This supersedes the earlier vertex-only arithmetic limitation for this backend.
- Fresh primary View after connecting the second virtual controller during active play focused quest-open; split/viewIsSplit remained false. A opened active panel with owner quest; B closed it. Crossed-threshold presentation fixture announced actual 59/29/9 seconds, one each.
- Genuine startup recovery isolated by freezing the old page via CDP before opening the replacement page (no old-page pagehide handler): document-start capture proved raw active record 100000 before main; new manager failed left, penalty 500, balance 99500, ordinary preset now, owner world. Closing frozen page afterward did not overwrite/charge again. Separate raw preparing record with no targets/deadline recovered left free at 99500, car preserved, ordinary now. This deliberate two-page recovery fixture is not supported multi-tab gameplay.
- Production readiness fault fixtures passed using real terrain methods and temporary scene/layer inputs: built/unattached remains not-ready; prepare flushes placement; built-null and successful null factory are valid-empty; deleted exhausted source remains failed/missing_source; throwing factory is build_error; cancellation during pending shared work returned cancelled in 16 ms; replacement layer generation returned cancelled_or_replaced. Pre-placement Start with never-settling readiness followed by Abandon preserved car/location, no targets/deadline, no penalty, owner quest.
- All-entrance full/phone sweep is still running; individual endpoint fixtures are not route walking. Results/visual inspection will be recorded separately after completion. Native Lamp hot edits and required highest-D/barrier walking trios remain outstanding.
- Scoped timing correction: final dated unlock now verifies epoch membership in its certified interval as well as elapsed preparation expiry, period, run/binding/catalog identity and clock health. A healthy ≤2000 ms backward wall correction must not unlock outside the interval for which full-opening eligibility was certified. Private certificate gains dated:boolean, fromEpochMs:number, untilEpochMs:number (exclusive end); public manager API/enums unchanged. Period projection/certificate calculation occurs before profile.prepare's exact raw reread; final admission is still pure predicates followed by the durable unlock write.
- New lifecycle fixture simulates a healthy -1000 ms correction during raw reread; it refuses unlock with preparation_failed, no spend. Focused three-file test command passes (45 subtests: 8 profile, 17 lifecycle, 20 drink). Stdin syntax checks on quest-system and system tests pass. check-js output inspected: checked/no FAILED. git diff --check passes.

## Entrance sweep finished — 2026-12-18

3811b87 timing fix/tests/accelerated findings committed and pushed. Accelerated full and phone catalogs both ready with 31 cafe/19 bar entries and the same 11 no_owned_frontage exclusions. All 100 intended endpoint fixtures passed real placement, ground/house presentation readiness and production purchase geometry with current grounded/floor state; wallet unchanged. All 50 full-tier door images inspected in contact sheets; see audit for height/sightline caveats and the complete authoritative full/phone coordinates, sign/business identities and exclusions. Streaming geometry/readiness was inspected at all 50 entries, but no separate per-door streaming screenshots in that batch. Controlled fixture placement is not walking-route evidence.

Actual Lamp runtime module-edit acceptance now runs in a separate headed Chromium with a minimal message-handler host fixture enabling hot(import.meta), real __lampLive change delivery and changed module source served through temporary HTTP instrumentation. It will test main during pre-placement preparation and main/manager/profile/definition edits during play. Native Lamp preview remains optional and unqualified. No result claimed until observed. Public APIs unchanged by this documentation-only update; previous 45-subtest and stdin syntax pass still applies. check-js inspected: checked/no FAILED; diff --check pass.

## Actual hot replacements finished — 2026-12-18

- e33c454 entrance inventory committed/pushed. Corrected its exclusion-table lead-in: nine no_owned_frontage, two no_clear_exterior_point (individual rows were already accurate).
- Real Lamp runtime reexecution passed in headed Chromium/phone using a minimal host message collector and changed HTTP module source. Pre-placement main edit retained car/location and same preparing run/container before the new real adapter safely placed/unlocked. Active edits to quest-system, quest-profile, drink-quests and main each rebuilt the manager, retained the exact same lasting container/run/targets and both deadlines (D1010), Midday and balance100000. Abandon afterward released policy and charged once to99500. Keep factory/inputs untouched. Runtime reports rerun/restored/shown; module execution revisions prove new code ran. This is actual module editing under a browser host fixture, not native Lamp preview qualification.
- Initial harness container.phase wait was corrected and rerun; no production failure inferred. Transient hot-rerun GL invalid-program warnings observed; frame reports resumed ~50 FPS, but no post-swap screenshot inspected. Nonempty purchase retention and Now hot edit still outstanding.
- Public APIs unchanged. check-js inspected: checked/no FAILED. diff --check pass. No JS changed in this documentation-only commit; previous stdin syntax/45-subtest results apply.
- Next acceptance work: actual on-foot highest-D/barrier trios; production wall/floor/fresh-collider cases; integration storage read/deletion/corruption/position-save and save-crossing-deadline cases; remaining UI/entry-point/time-boundary cases; full-tier spawn and separate streaming door visual pass. Native Lamp preview/physical controllers/other browser/mobile hardware remain optional unqualified environments.
