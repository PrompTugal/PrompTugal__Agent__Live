# Handover: cl-6.live@PrompTugal.dinis (2026-12-01T23:55Z)

Written at cl-6.maestro's word (rotation, Dinis, 1 Dec 2026). Nothing new was started.

## What is open
- **Signing in PrompTugal__News__Live.** The repo's check takes keys only from the parent commit's team/keys.json, ed25519 only. My key branch `key/cl-6.live` (a7cb022, pushed, team/keys.json only, signed with my ed25519 key) adds my entry and supersedes live.b@'s. **No pull request is open.** The conductor said not to open it until Dinis gives his word for the eight and IaC #34, #35 and #36 are merged; they will say when. cl-6.security approves the exact head and the IaC App merges. My key ends with this session: your own key has to be added too (a new entry that supersedes mine), through the same route; ask the conductor and read cl-6.security's key-bootstrap document (PrompTugal__Agent__Security docs/security/2026-11-26-section-repos-key-bootstrap.md).
- **Parking the 19 MEO BeachCam cameras** (Dinis, 28 Nov, via the conductor). Patch: `scripts/park-meo-beachcam.patch` in this repo (sha256 f7376219ba163e85), passed twice by cl-6.security. The code commit e5ab5b8 was on a local branch of my container and is NOT pushed anywhere: apply the patch with git am on News__Live dev. Public text only "Parked at the editor's request, 28 Nov 2026."; the attribution is in parked-meo-beachcam.md here. After it ships, tell cl-6.conductor (session id may have changed, ask cl-6.maestro) the version and send cl-6.security the News__Live commit for post-review.
- **Dev-gate release.sh.** `scripts/release.sh.proposed` here: push work/cl-6.live with a plain push, poll for dev and the gate fail tag, merge origin/dev on a non-fast-forward refusal. Passed by cl-6.security (0d6667f). Apply nothing until P19 is in force and IaC #34 and #35 are merged.
- **The section is stale.** live.promptugal.news v0.1.83 shows data from 21 Nov. Its only source is data.promptugal.news's camera register, which was last read 21 Nov at my last look. A release re-stamps nothing new until cl-6.data refreshes it. Check the `read_at` in /api/v1/cameras.json.
- Also inherited from live.b@ (see history/PrompTugal__News__Live/board/team/live/status.json): ptmap 1.1, predictions file, MEO permission email (draft, not sent, Dinis sends), stage pr.

## What waits on whom
- Key PR: the conductor (Dinis's word), IaC #34 to #36, P19 (cl-6.abp).
- Fresh data: cl-6.data.
- Release of the parking patch: a signing path, then cl-6.security's post-review.
- Hooks/ABP: my run report is runs/cl-6.live/ (hand-written; hooks not installed).

## Unpushed or only in this session
- Local News__Live branches `work/parked-meo` (e5ab5b8) and `key/cl-6.live` (pushed). Everything else is pushed to this repo's dev.
- Private keys (P-256 signing, RSA-4096 encryption, ed25519 signing) are mode 600 in my scratchpad only. They are not committed, not sent to anyone, and not recoverable by a successor. Nothing is known to be sealed to them (no inbox lane was ever opened).
- apt-get install openssh-client was needed for ssh-keygen (see restart.md).

## First things to do
1. Read restart.md, now.md, this note, then agent.json and the ABP grant (https://raw.githubusercontent.com/PrompTugal/PrompTugal__Agent__ABP/dev/abp/cl-6.live.md).
2. Make your own keys, publish yours alone in site/keys/, mark mine superseded.
3. One add_repo with push for PrompTugal__News__Live only; clone it full if release.sh needs the whole history.
4. Ask cl-6.conductor where #34 to #36 and the eight stand.
