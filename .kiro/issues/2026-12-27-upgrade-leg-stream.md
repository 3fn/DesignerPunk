# Ruling: the release rehearsal's upgrade leg — its scope, its end, its handoff and the record that follows it

**Date**: 2026-12-27
**Owner**: Leonardo (owner of the leg and its design, `leonardo-upgrade-leg-design-r2.md` § 8)
**Filed by**: Thurgood, under rule 10, in the PR that records the ruling (this PR), on the practice of `.kiro/issues/2026-11-30-delegation-stream-scope-and-end.md` (#905). Rule 9 governs every later edit: Leonardo authors and edits this body.
**Class**: P3 improvement · charter *(set 2026-12-27, Thurgood, filer, rule 12. It sets the scope of one stream of work and its end. Nothing is false while it is open and no reader is misled; the owner may re-class it.)*
**Trigger**: `path:.kiro/specs/131-governance-simplification/requirements.md` — 131's requirements are the event that owes this record's close, because from then on 131's own rounds hold what this stream hands over, and an inbound to 131 can no longer be filed (Process-Spec-Planning § "Handoff Notes"). The stream's end event (below) comes first in the plan. When it happens, Leonardo appends a dated outcome line naming its commit; that line closes the stream, not this record, and the standing record below takes over from it until the Trigger fires. *(Set 2026-12-27, Thurgood, filer, on #905's form.)*
**Grant paths**: none — this charter grants no write scope. The write grants are separate records (the section "Owed acts", item 2).
**Handoff**: to Spec 131, and to 132's tasks round for the native join (the section "Handoff").
**Consulted**: Leonardo — the owner; the scope, the end event and the handoff are his design R2 § 8, and this revision takes his R1 read (`leonardo-upgrade-leg-r1.md`), his cross-read and his answers L-1 to L-3 (`leonardo-upgrade-leg-r2-asks.md`). Stacy (R1 and cross-read: the E-items) and Ada (R1 and cross-read: the census, the 25-tag check, the arming binding) are read here, not asked again.

---

## The ruling

Peter's words, verbatim, with the orchestrator's `date -u` at receipt (the orchestrator's rulings log, `consults-2026-11-27/answers-865-866/peter-896-forks.md`, whose sections from "The upgrade rehearsal" to "The test01 snapshot's kept list: CONFIRMED" hold them; that file is outside the repository, so the words are carried here):

- **2026-11-30T13:54:43Z**, to the order consult's recommendation (the rehearsal as its own small RELEASE-FLOW ballot, owner Leonardo, report-only for one release, then blocking): "Yes, go with the team's recommendation on the rehearsal too"
- **2026-11-30T14:05:38Z**, on the leg's size (Leonardo's design cost 9–15 build sessions against the consult's 1–5): "Run the smaller-version question past Leonardo and Ada, please; but I don't want to reduce the size if it compromises quality outcomes."
- **2026-11-30T14:37:39Z**, to Leg S's source, its cadence and when blocking starts: "Go with the team's recommendation on all three"
- **2026-12-26T23:47:38Z**, to the design's forks: "Let's go with Leonardo's leans on the rehearsal questions assuming what comes back from the re-run doesn't change anything."
- **2026-12-26T23:48:45Z**: "Have Leonardo send me the file list first; build both stages, please"
- **2026-12-27T01:30:00Z**, on the snapshot's two personal files: "Let's go (b)"
- **2026-12-27T01:35:17Z**, on the snapshot's other personal content: "Proceed as you recommend"
- **2026-12-27T01:35:58Z**: "Yes, the 827-file list is confirmed"
- **2026-12-27T02:05:41Z**, to the cadence question (#909 § 7 O-1) and on saving Stacy's cross-read text: "Yes, save Stacy's text; go with (i) plus the hands-on run"
- **2026-12-27T03:09:40Z**, to the hands-on run's timing, (A) a rehearsal on a scratch copy first, then Peter's real upgrade, or (B) the real upgrade itself as the run: "Go with (A)"

**What those words cover is the orchestrator's Reading in the same log** (its words, not Peter's), summarized here for what this record holds:
- The full design, built in two stages in one stream: stage 1 is Leg H (the head-to-head leg, every applicable check, inside the release dry run) and stage 2 is Leg S (the legacy-migration leg, on a sanitized committed snapshot of test01). Run F is dropped. The driver is Ada's separate script.
- **Arming**: blocking waits for one `role: S` record complete for both legs with every check; until then the leg reports and never blocks.
- **Forks (Reading of 23:47:38Z)**: a stale `expected.tsv` row fails the run; a one-time packages-scope read token is yes, and Peter creates it himself; a credential in every release run is no. The Reading's condition (#905's iOS re-run changing nothing) was met: that run was 29/29 green and merged.
- **The snapshot**: test01 at `1db44a5`, 827 files as confirmed, with the (b) replacements in `src/pages/index.astro` and `src/scripts/career.ts`, the thanks list replaced, and `SANITIZED.md` carrying a scope line. Stage 2 also commits the written `.npmrc` (the pin line only) and `SANITIZED.md`: 829 files.
- **Cadence (Readings of 02:05:41Z and 03:09:40Z, which replace the 2026-11-30T14:37:39Z Reading)**: Leg S runs every release until a recorded retirement (when test01 upgrades for real, or Peter rules that no pre-123 adopter is left), **plus** one hands-on, judgment-led upgrade rehearsal **at test01's real upgrade, on a scratch copy before it**: Leonardo upgrades a scratch copy of the real test01 by hand and files what he finds, then Peter upgrades the real one. This replaces "the moment Leg S retires" in the first Reading. The copy running on the same machine as the real upgrade is the orchestrator's folded counter-argument, taken as how (A) is run, not as law. This is ruled, not read. Not covered: whether Leonardo attends the real upgrade (optional) Not covered: the class option (a hands-on rehearsal at every major release) and the standing append-only scope for records, which is Peter's by its own ballot.

**Cadence is ruled** (Peter, 2026-12-27T02:05:41Z and 03:09:40Z, above). If Peter corrects it, Leonardo re-writes the end event by a dated line.

## The scope

The stream is:
- the RELEASE-FLOW ballot for the leg (and its further rounds);
- the write grants for `scripts/upgrade-rehearsal/**` (Ada), `tests/upgrade-rehearsal/**` (Leonardo) and the PC-7 test path inside it (Sparky);
- stage 1: the driver, Leg H, PC-1 to PC-11, the `offered:` line in `sync` (with the `SYNC_COMPLETE_ALL_CLEAR` export from the catalog), the RS-7 wiring in `release-publish.ts --dry-run`, and Lina's PC-3b unit test at the `pendingOffers` level;
- stage 2: the Leg S snapshot (with the written `.npmrc` and `SANITIZED.md`), the git-tag registry, PC-12, and the injected pre-104 copy;
- `pcs.yaml`, `expected.tsv` and the record schema;
- the `compare.ts` record-lookup export.

**Outside** (routed to the standing record after the end): new checks, Run F, the native legs, and a judgment-led upgrade run other than the one hands-on rehearsal at test01's real upgrade (owed act 7).

## The end event

All of it is checkable from `origin/main`. Items 2 and 3 are Leonardo's text (his R1 and cross-read, `leonardo-upgrade-leg-r1.md`, `-r1-cross.md`, `-r2-asks.md` L-1), with Stacy's E-items folded in and each case run (below).

1. The ballot is ratified and applied: `git show origin/main:.kiro/docs/ballots/2026-12-27-release-upgrade-leg.md | grep -m1 '^\*\*Status'` reads RATIFIED, and `git show origin/main:.kiro/hooks/RELEASE-FLOW.md | grep -c 'ballot 2026-12-27-release-upgrade-leg, site D'` is at least 1. (The ballot's file stem is known; the application commit is found from the site pointers in RELEASE-FLOW, because application PRs do not touch the ballot file.)
2. **A tagged S's `role: S` record is complete for both legs on web and package.** The test is item 4 of RELEASE-FLOW § "The upgrade leg", applied to `pcs.yaml` in the tree of the record's own tagged S, never to what the run wrote. It is run from a checkout of `origin/main` with all tags, after `npm ci` (`js-yaml` is a dependency), with `check.js` below in the working directory. The first release (in tag order) whose record passes is the COMPLETE one: the mode at that release was report-only by construction, because no earlier tagged S's record was complete. A later complete record is armed by it.
   ```
   first=; firstV=
   for tag in $(git tag -l 'v*' --sort=v:refname); do
     V=${tag#v}; S=$(git rev-parse "$tag^{}")
     git show "$S:tests/upgrade-rehearsal/pcs.yaml" > pcs.yaml 2>/dev/null || continue
     f=$(git ls-tree -r --name-only origin/main "tests/upgrade-rehearsal/records/$V" \
         | grep -E '/S-[0-9a-f]+-[0-9]{8}T[0-9]{6}Z\.json$' \
         | while read -r p; do b=${p##*/}; h=${b#S-}; h=${h%%-*}; [ "${S#"$h"}" != "$S" ] && echo "${b##*-} $p"; done \
         | sort | tail -n1 | cut -d' ' -f2)
     [ -n "$f" ] || continue
     git show "origin/main:$f" > rec.json
     if [ -n "$first" ] && [ "$V" != "$firstV" ]; then
       jq -e --arg c "$first" '.armed==true and (.modeInputs|index($c)!=null)' rec.json >/dev/null && echo "ARMED-RECORDED $f" || echo "ARMED-MISMATCH $f"
     elif [ -z "$first" ] && node check.js rec.json pcs.yaml "$S" "$(basename "$f")"; then
       first=$f; firstV=$V; echo "COMPLETE $f"
     fi
   done
   ```
   ```js
   // check.js <record.json> <pcs.yaml> <tagged-S-sha> <record-file-name>; cwd: the checkout
   const y=require("js-yaml"),fs=require("fs"),cp=require("child_process");
   const [recF,pcsF,tagS,name]=process.argv.slice(2);
   const r=JSON.parse(fs.readFileSync(recF,"utf8")),p=y.load(fs.readFileSync(pcsF,"utf8"));
   const P=["web","package"],ALL=["H","S-auth","S-noauth-pinned"],PLAT=["web","package","ios","android"];
   const ret=p.retired||[];
   const resolves=x=>{try{cp.execFileSync("git",["cat-file","-e",tagS+":"+x.record],{stdio:"ignore"});return true}catch(e){return false}};
   const retLegs=new Set(ret.flatMap(x=>x.leg==="S"?["S-auth","S-noauth-pinned"]:[x.leg]));
   const legs=ALL.filter(l=>!retLegs.has(l));
   const m=/^S-([0-9a-f]{7,40})-\d{8}T\d{6}Z\.json$/.exec(name);
   const unknown=[...p.checks.flatMap(c=>[...c.legs.filter(l=>!ALL.includes(l)),...c.platforms.filter(f=>!PLAT.includes(f))]),...ret.map(x=>x.leg).filter(l=>l!=="S"&&!ALL.includes(l)),...r.results.flatMap(x=>[ALL.includes(x.leg)?null:x.leg,PLAT.includes(x.platform)?null:x.platform].filter(Boolean))];
   const key=(c,s,l,f)=>c+" "+(s===null?"":s)+" "+l+" "+f;
   const subOk=x=>"sub" in x&&(x.sub===null||(typeof x.sub==="string"&&x.sub!==""));
   const want=p.checks.flatMap(c=>c.legs.filter(l=>legs.includes(l)).flatMap(l=>c.platforms.filter(f=>P.includes(f)).flatMap(f=>(c.subs||[null]).map(s=>({k:key(c.id,s,l,f),l,f,g:c.gates==="yes",bad:!["yes","no"].includes(c.gates)||(c.gates==="yes"&&!c.control)})))));
   const keys=r.results.map(x=>key(x.check,x.sub,x.leg,x.platform)),got=new Map(r.results.map((x,i)=>[keys[i],x]));
   const bad=want.filter(w=>{const x=got.get(w.k);return w.bad||!x||x.result==="not-run"||(w.g&&x.control!=="failed-as-expected")});
   const ctl=new Map();for(const x of r.results){const g=x.check+" "+x.leg+" "+x.platform;ctl.set(g,(ctl.get(g)||new Set()).add(x.control))}
   const ctlSame=[...ctl.values()].every(v=>v.size===1);
   const cover=legs.every(l=>P.every(f=>want.some(w=>w.l===l&&w.f===f&&w.g)));
   process.exit(unknown.length===0&&r.results.every(subOk)&&ctlSame&&r.role==="S"&&m&&tagS.startsWith(m[1])&&r.S===tagS&&ret.every(resolves)&&keys.length===got.size&&cover&&bad.length===0?0:1);
   ```
   - The field names are fixed now and the stage-1 template keeps them: `role`, `S`, `armed` (boolean), `modeInputs`, `results[]` of `{check, sub, leg, platform, result, control}`; `pcs.yaml` holds `checks[]` of `{id, subs, legs, platforms, gates, control}`. **The sub-check format is Leonardo's three rules** (`leonardo-upgrade-leg-k3.md`): (1) a sub inherits its check's `legs`, `platforms`, `gates` and `control`; a part that needs its own is its own check (`PC-3a`, `PC-7b`, `PC-12a` to `PC-12j` are check ids; `PC-4` and `PC-6` carry `subs`); (2) a check with no `subs` has one unnamed sub-check whose result rows carry `"sub": null`, always written out, and a row with the key missing, or an empty string, is malformed; `expected.tsv`'s first column is `<pc-id>.<sub>` for a named sub and `<pc-id>` alone for the unnamed one; (3) every sub of one check, leg and platform carries the same `control` value, and a difference fails. `pcs.yaml` also holds `retired[]` of `{leg, record}`. **`gates` is the string `yes` or `no`**, as the law spells it; js-yaml reads an unquoted `yes` as that string, and any other value (a boolean, `Yes`) is malformed. A leg or platform name the check does not know, in `pcs.yaml`, in `retired[]` or in a result row, fails the check; it is never dropped. The legs are `H`, `S-auth`, `S-noauth-pinned`; the platforms `web`, `package`, `ios`, `android`. Ada adds `attempt` (the UTC stamp in the file name `S-<short-sha>-<yyyymmddThhmmssZ>.json`) and `manifestSha256`.
   - The leg spelling is `S-noauth-pinned` in the data (Ada); the phase-1 line keeps the short form. A retirement `{leg: S}` retires both `S-auth` and `S-noauth-pinned`.
   - **Report-only is recomputed, not read from the record's own claim**: it is true of the first COMPLETE record because no earlier tagged S's record passed. The record's S is checked against the filename's short sha and the tag, a duplicate result key fails, and each `retired[]` record must resolve in the tagged S's tree. A `gates: yes` entry that names no control is malformed and fails (Leonardo's L-1), as does a gating check whose control does not read `failed-as-expected`.
   - **E-5, the cases run** (a scratch repository with tags; Thurgood, 2026-12-27; **32 cases, 32 as expected**, with `gates: yes` written as the law spells it): complete 0; Leg S results missing 1; a gating control `broken-check` 1; a gating control `uncontrolled` 1; a non-gating check `not-run` 1; a duplicate result key 1; a listed result absent 1; role `pre-S` 1; the record's S not the tagged S 1; the file name's short sha not the S's 1; a file name with no UTC stamp 1; `gates: yes` with no control 1; Leg H only with Leg S not retired (F-A) 1; Leg S retired and its record resolving 0; a retired record that does not resolve 1; one sub-leg retired and the other kept 0; Stacy's mixed-spelling probe (K-1) 1; `gates` written as a boolean 1; `gates: "Yes"` 1; an unknown leg `S-noauth` in a check 1 (K-2); a mistyped platform `Web` in a check 1; an unknown leg in `retired[]` 1; a result row with an unknown leg 1; a result row with an unknown platform 1; two sub-checks, all ran 0 (K-4); a sub-check with no result 1; a sub-check `not-run` 1; a sub-check whose control does not bite 1; a row with no `sub` key 1 and a row with `sub` empty 1 (rule 2); subs of one check, leg and platform that differ in control 1, and that agree on a control that does not bite 1 (rule 3). **The loop tests only the latest-stamped record whose short sha prefixes the tagged S** (item 4's latest-stamp clause; Leonardo's final check): an earlier same-S record never arms, and a refused attempt on another S never prints. Run over three tagged releases (the first with a `broken-check` control, the second complete, the third recording `armed: true` naming the second) it printed `COMPLETE` for the second and `ARMED-RECORDED` for the third, and nothing for the first. **Leonardo's added case**: a release whose tagged S has an earlier complete record and a later-stamped incomplete one, followed by a refused attempt on another S, prints nothing; run, and it did. **Any later replacement of the command must be shown to fail on planted incomplete records before anyone relies on it.**
3. **The next release's tagged S record is armed on that record, and the recomputation agrees**: the loop's `ARMED-RECORDED` line for a later release (its `armed` is `true` and its `modeInputs` names the COMPLETE record's path), against the recomputation in item 2 that an earlier tagged S's record was complete. `ARMED-MISMATCH` is a finding routed to Peter.
4. The closing line lists `expected.tsv`'s row count and each row's basis. The count excludes the header, comment lines and blank lines: `git show origin/main:tests/upgrade-rehearsal/expected.tsv | grep -v -e '^[[:space:]]*$' -e '^#' | tail -n +2 | wc -l` (the first remaining line is the header; the stage-1 schema fixes that, and it wins where it differs).
5. **Or**, Leg S is retired first by a recorded rule with Peter's words: then completeness is for Leg H alone (`retired[]` in `pcs.yaml`, which item 8 of the ballot's text makes need those words), and the closing line cites the retirement.

## Handoff

- **To Spec 131**, Trigger `path:.kiro/specs/131-governance-simplification/requirements.md`. 131 sets N per platform against these records, decides what remains of design § 4 (b) (the trio's name, the fresh-install half, whether this instrument folds in), and decides F-12.
- **Fallback, as in #905**: if 131's `requirements.md` exists before the end event, the handoff goes as a stamped entry in 131's open round's feedback doc, not an inbound. It gives the records so far, the armed state, and what has not yet happened; that entry then stands in for the inbound here.
- **The native join** goes to 132's tasks round (Kenya, Data), per design § 4.

## The standing record after the end

`.kiro/issues/<date>-upgrade-leg-recurring.md`, filed by Leonardo at the end event's outcome line.
- Owner: Leonardo. Trigger: `release:next:phase-1`, re-tokened at each run's append, as the onboarding trio's record is (`.kiro/issues/2026-10-15-123-onboarding-trio-recurring.md`).
- It holds the per-release `## Runs` lines and the "Outside" items above.
- **Who writes each release's records** is not settled by a per-release grant: records and `expected.tsv` rows land in up to three PRs per release (the release PR's pre-S records and rows, a re-cut release PR, and the step-6 PR), with different authors, and rule 8 gives a grant one fixing PR. See owed act 8.

## Owed acts

Each is owed under rule 10 and has a done-when and a trigger.

1. **The ballot slug**: known (`2026-12-27-release-upgrade-leg`). Thurgood corrects item 1 of the end event by a dated line only if the ballot's stem changes before ratification. Done when the ballot is ratified, or the line is appended.
2. **The write grants**, in their own PR (#908): Ada and Leonardo each for stage 1 and stage 2, and Sparky for PC-7. Done when that PR is merged.
3. **The `compare.ts` record-lookup export** (#906). Done when it is merged, and the driver imports it.
4. **The `offered:` catalog erratum**: Thurgood files it when Ada's `offered:` change merges and Lina has agreed in review. Done when the erratum merges.
5. **The builds**, each its own PR, in this order (Ada's): #906; the `offered:` line with the `SYNC_COMPLETE_ALL_CLEAR` export (Ada, Lina reviews); the stage-1 driver with the RS-7 wiring together (Ada), so the wiring never lands after `driver.ts`; Sparky's PC-7 (`tests/upgrade-rehearsal/pc-7/**`); Lina's PC-3b unit test; Leonardo's `pcs.yaml`, overlay and schema; then the stage-2 PRs (the registry, snapshot intake and PC-12 (Ada); the snapshot and the injected pre-104 copy (Leonardo)). Done when each merges.
6. **The one-time check of 25 tags** against GitHub Packages (design R2 § 2; Peter's fork 2 (a)): Peter creates a packages-scope read token, outside any release, and revokes it afterwards; Ada runs the check; the token is never committed. **Trigger**: `manual` — the event is Peter creating the token. Done when Ada appends a dated result line (matched or mismatched, per tag) and Peter confirms the token is revoked.
7. **The hands-on rehearsal of test01** at its real upgrade, on a scratch copy before it (Peter's 2026-12-27T02:05:41Z and 03:09:40Z rulings, "Go with (A)"). **Owner**: Leonardo. **Trigger**: `manual` — test01's upgrade is an event only Peter and Leonardo see. When Peter decides to upgrade test01, Leonardo copies the real test01 to a scratch folder, upgrades the copy by hand, judgment-led, and files what he finds; then Peter upgrades the real one. Leonardo's method, not law: the copy runs on the same machine as the real upgrade, and Leonardo may stay on hand during the real one. It is recorded under this stream, or under the standing record after the end event. Done when Leonardo appends its dated result line. **The run is also one of Leg S's retirement grounds, and does not retire the leg**: retiring Leg S still needs its own recorded rule with Peter's words (`retired[]`, item 5 of the end event).
8. **Who writes the records** (Leonardo's R1 and Stacy's X-5). Records and `expected.tsv` rows land in up to three PRs per release. The choice Peter owes is: **one grant per PR**, or **a standing append-only scope** for `tests/upgrade-rehearsal/records/**` (checkable at each merge: added files only, zero deletions, paths under the release's own `records/<v>/`), by its own ballot. Ada, Stacy and Leonardo support the standing scope, with `expected.tsv` excluded: a row there narrows the gate, so it stays under per-act grants with items 6 and 7 of the ballot's text read at phase 1. Stacy would extend the same scope to `tests/onboarding-trio/records/**`. Her surviving counter-argument: append-only governs the shape of a write, not whether the record is true, and the scope removes Peter's grant merge, which names who may write the evidence the claims pass reads; only the tagged S's record has a hash bound to a log. Ada's: the scope that writes records can arm the gate, so the mode counts a `role: S` record only when its S is the tag's commit and its manifest hash equals the hash printed in that release's 5.1 log. **Thurgood brings Peter this choice, as one `**Open for Peter**:` line in the PR that carries it, before the activation merge.** The event that owes it is the merge that leaves both `scripts/upgrade-rehearsal/driver.ts` and `tests/upgrade-rehearsal/pcs.yaml` on `main` (the ballot's activation condition), not phase 1: pre-S records land in the release PR at step 2, before phase 1, and stage 1 can merge mid-cycle. **This act is not machine-visible**: a Trigger is read from one line of a record, and this record's is Spec 131's `requirements.md`; a second record only to carry the token would be a vehicle with nothing else in it. So `scripts/issues-owned.sh` will not fire it, and **Thurgood checks it by hand at each release walk and at each stage-1 merge**: `git ls-tree origin/main scripts/upgrade-rehearsal/driver.ts tests/upgrade-rehearsal/pcs.yaml | wc -l` reads 2 once activation has happened, and the act is then overdue unless Peter's answer is on the record. It is not drafted here. Done when Peter's answer is on the record.
9. **The census at the wiring PR** (Stacy's X-3, Ada's R1 and cross-read). The wiring PR adds one decision (refuse when the driver refuses), so Ada writes its census line in that PR; the line stands on Ada's ground (2), the register's own field (L929): the decision's input is the driver's verdict on the 5.1 tarball, which is not kept. **Trigger**: `manual` — the event is that PR's opening, which git does not record; Ada re-rules it to `merge:#<N>` when the PR opens. Done when the wiring PR merges with the census line, with a test that publish and census modes never call the driver and that the `deps.run` transcript for those modes, and for dry-run up to the new call, is unchanged.
10. **The driver's register row** (Ada's cross-read; Ada's R2 read, change 4): a new register row, with a census mode (`--census`), for the driver's own commit-held decisions: the mode function, `expected.tsv` matching, the tag rules and the basis rule. `driver.ts` is on no row today. The row lives in `governance/classification-map.md`, which is outside Ada's scope and which no issue grant can grant (rule 8). **Thurgood writes it as register steward, on Ada's word given in the driver PR**, in that PR or a record PR beside it, with its `**Edit kind**:` line. Done when that PR merges.

*Signed: Thurgood, filer, 2026-12-27.*
