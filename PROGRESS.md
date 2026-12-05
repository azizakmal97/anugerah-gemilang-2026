# Progress Tracker

**Active phase:** _none_ (P01 to P07 done)
**Last update:** 2026-11-17, Opus 5.5 (P07 done: audit fixes live in Apps Script, sheet look, urus setia two sijil)
**Last commit:** _none yet_
**Plan reference:** `AUDIT_AND_ROADMAP.md` (if exists) OR project README roadmap section.
**Model strategy:** the global rule `~/.claude/CLAUDE.md` section 1 (without it: `AGENTS.md` → "Model Selection per Task"); this project's overrides in `CLAUDE.md` §22. Every phase below MUST carry an explicit `Model:` and `Effort:` line.

---

## Resume instructions for new Claude sessions

Read this in order on EVERY session start (after CLAUDE.md auto-loads):

1. Read **CLAUDE.md** (auto on session start) — pay attention to §13 resume protocol.
2. Read **THIS file** (`PROGRESS.md`).
3. Run `git log --oneline -20` — see recent commits including `wip:` markers from any dying session.
4. Run `git status` — see if any file is mid-edit (signal of dying-session death).
5. Find the phase marked `🟡 in-progress` below — that's where work continues.
6. Read its "Plan for this phase" sub-section + cross-reference with wip commits + uncommitted files.
7. Decide:
   - Uncommitted changes match the plan → finish in-flight edit, commit it.
   - Uncommitted changes don't match plan → likely garbage, `git checkout -- <file>` to discard.
   - No uncommitted changes → continue from next bullet in plan.
8. Run phase verification (`typecheck + build + test`) before doing more work.
9. Resume per the plan.

---

## Per-edit discipline (the only way to survive token-limit death)

**Assume the session can die after ANY tool call.** Every edit gets its own commit immediately. Never batch.

```
# Per-edit pattern:
1. Edit/Write ONE focused change.
2. Run: typecheck && build (verify compiles).
3. Run: git add <file> && git commit -m "wip(phase-id): brief desc".
```

At phase end:
1. Run all verification (typecheck + build + test).
2. Edit this file → mark phase `done` + summary + commit hash.
3. Commit: `done(phase-id): summary`.

If session dies mid-phase, NO MARK as done. Next session picks up exactly where stopped.

---

## Three-layer death defense (proactive, not reactive)

When the Claude session hits the token / usage limit, it **dies without warning** — no exit message, no closing commit, no summary. Whatever was about to happen in the next tool call simply does not happen. Defense must be proactive — assume death is possible after ANY tool call.

### Layer 1 — Intent on disk BEFORE action

At the START of every phase (not the end), the FIRST two tool calls are:

1. Edit this file → mark phase `🟡 in-progress` AND write its "Plan for this phase" block (explicit list of edits to make).
2. `git add PROGRESS.md && git commit -m "wip(<phase-id>): starting <brief>"`

If the session dies after step 2, the next session reads this file and sees both "what I was about to do" and a clean git state.

### Layer 2 — Commit + push after EVERY small edit (not at end of phase)

Each tool-call edit is its own checkpoint:

```bash
# Per-edit pattern (every meaningful change):
1. Edit one focused file/region.
2. typecheck && build   # verify still compiles
3. git add <file> && git commit -m "wip(<phase-id>): <brief>"
   # post-commit-push.js hook auto-pushes to remote.
```

Worst case if session dies mid-edit = ONE file half-modified. `git status` shows it. Next session reads the plan → either finishes that one edit or `git checkout -- <file>` and retries. `wip:` prefix makes it clear which commits are intermediate; squashing with `git rebase -i` at phase end is optional.

**Push is non-negotiable.** Local-only commits die with the disk. Remote push survives machine swap. The `post-commit-push.js` hook auto-runs after every successful commit. If push fails (offline / no remote / auth), commit stays local and the next successful push catches up — but be aware: if both disk AND offline window coincide, work IS lost. Configure a remote on day 1.

### Layer 3 — Phase completion is a SEPARATE final action

```bash
# Phase-completion sequence:
0. If the phase has a spec: run `/done-check`. Only `DONE-CHECK: PASS` continues.
1. Run all verification (typecheck && build && test).
2. Edit this file → mark phase ✅ done + summary + last commit hash.
3. git add PROGRESS.md && git commit -m "done(<phase-id>): <summary>"
   # auto-pushed by post-commit-push.js hook
```

If the session dies BEFORE step 2, the phase stays `in-progress`. Next session reads the wip commits + runs verification → decides if work is actually complete and marks done.

### Anti-patterns to avoid

| Don't | Do |
|---|---|
| "I'll commit at the end of the phase" | Commit after every edit |
| "Let me make all the edits, then run tests" | Run typecheck + build after each edit, before commit |
| "I'll update the progress file when done" | Update progress file FIRST, commit it, THEN do work |
| Squash commits as you go (slow + risky) | Leave `wip:` commits, squash at phase end if time permits |
| Trust that "the AI will know to clean up" | Assume session dies after every tool call; plan accordingly |

### Optional safety net — auto-checkpoint cron

Belt+suspenders mode for the paranoid: a 5-minute cron / GitHub Actions workflow during active refactor windows:

```bash
# scripts/auto-checkpoint.sh
if [ -n "$(git status --porcelain)" ]; then
  git add -A
  git commit -m "auto-checkpoint: $(date -Iseconds)" --no-verify
fi
```

Trade-off: commits broken intermediate states. Easy to `git reset` later. Use only if the `wip:` commit discipline isn't enough on its own.

---

## What lives where

| File | Purpose | Updated when |
|---|---|---|
| `CLAUDE.md` | AI agent root instructions. §13 = session-start protocol. | Once, at start of project |
| `PROGRESS.md` | Live state of all phases | After every phase status change |
| `AUDIT_AND_ROADMAP.md` (if exists) | Full plan — referenced by progress tracker | Rarely (only on plan revisions) |
| `audit-history/` (optional) | Frozen records of closed audits (e.g. `audit-history/2026-05-10-security.md`) | Never edit after closing |
| `specs/<slug>.md` | WHAT one feature must do and how we know it's done | When the feature is agreed; `/done-check` reads it |
| `git log` | Commit hashes per phase | Every commit |

### Audit-history convention

When an audit is fully closed (all findings resolved), move it to `audit-history/YYYY-MM-DD-<scope>.md`. Frozen — never edit after move. New audits start fresh from `AUDIT_AND_ROADMAP.template.md`. Keeps history queryable without polluting active plan.

---

## Stopping criteria (when it's safe to pause)

Acceptable pauses:
- End of any phase (clean break, all tests green).
- End of any week.

Do NOT pause:
- Mid-phase (commit + resume notes first).
- Mid-migration (always finish + verify a migration in one session).

---

## Owner check-in cadence (non-coder friendly)

Every Friday:
1. Read week's `PROGRESS.md` updates. Do every `Waiting on owner` step first: the AI cannot do them for you, and work that depends on them stays parked until you do.
2. Click through the live app — does anything feel different?
3. Run `npm test` (or preset equivalent) locally — all green?
4. Check latest commits — anything surprising?
5. If anything unclear, ask the AI to explain in plain English (reference `docs/HANDOVER.md` glossary).

---

## Phase Status Legend

- ⬜ pending
- 🟡 in-progress
- ✅ done
- ⛔ blocked
- ⏭️ skipped
- ⏸ waiting for a different model; `/autonomous` resumes it when a session on that model runs

---

## Phase Log

> Add phases below as work proceeds. One block per phase.

### ⬜ EXAMPLE-P00 — Example phase title

**Status:** pending
**Started:** _YYYY-MM-DD_
**Completed:** _YYYY-MM-DD_
**Commits:** _hash → hash_
**Spec:** _specs/<slug>.md, or none_
**Model:** _Sonnet | Opus | Haiku | DeepSeek Pro | DeepSeek Flash | Gemini Pro | Gemini Flash — see `~/.claude/CLAUDE.md` section 1_
**Effort:** _low | medium | high_

**Plan for this phase:**
- [ ] Edit file A *(Model: ...)*
- [ ] Add file B *(Model: ...)*
- [ ] Test C *(Model: ...)*

**Delivered:**
- _list what shipped_

**Safeguards added (plain words):**
- _e.g. "If someone double-clicks Pay, they are charged once." See `.claude/rules/production-readiness.md`_

**Waiting on owner:**
- _steps only you can do (account settings, decisions), click by click. Empty = nothing_

**Verified:**
- _typecheck / build / test outputs_

**Rollback:**
- _how to undo if needed_


### ✅ INIT-P00 — Project bootstrap

**Model:** Opus 5.5 · **Effort:** medium (owner choice)
**Status:** done
**Started:** 2026-11-17
**Completed:** 2026-11-17

**Delivered:**
- Batik event page live on GitHub Pages, three clock modes, official logos.
- Template applied and adapted to a static site: node:test tests, check-site build, file budgets, CLAUDE.md.
- antislop checker now reads linked local stylesheets (was reporting every class as undefined); same fix pushed to vibe-coding-template (1622c58).
- Plan confirmed by owner: one QR. Before: countdown. 5 Dec 12 pm: big "Sahkan Kehadiran" button, tentatif, hotel map. After 6 pm: "Isi maklum balas dan dapatkan sijil".
- Official tentatif (AJK Protokol) added as a schedule section.

**Safeguards added (plain words):**
- If a Google Form link is missing, the button says so instead of going nowhere (no dead links).
- Phones can no longer be pushed sideways by the spinning medallion (viewport overflow).

**Verified:**
- `npm run lint`, `npm test` (7 pass), `npm run build`, `check-file-sizes` all green.
- Mobile 375 px: page width equals screen width, 16 px gutters both sides.

---

### ✅ P01 — Google Forms for attendance and feedback

**Status:** done
**Completed:** 2026-11-17
**Started:** 2026-11-17

**Model:** Sonnet 5.5 · **Effort:** medium

**Plan for this phase:**
- [x] Attendance form: nama penuh (as on certificate), klinik, emel. Nothing else.
- [x] Feedback form: short rating + comments, plus emel for the e-sijil.
- [x] Paste both "Send" links into `SETTINGS` in `app.js`; test now sets an empty link itself.
- [x] Print QR to the live URL for the registration desk: A4 poster in the batik theme, built by `print/make_qr_poster.py` into `hi-tea/qr/` (PNG 300 dpi + PDF), scan-checked at five sizes.

**Delivered so far:**
- Both forms built 2026-11-17 by `scripts/create-forms.gs` on azizakmal@moh.gov.my (Apps Script project "Untitled project"), saved in Drive folder PKPD BP/hi-tea with one response sheet "Anugerah Gemilang 2026 - Respons".
- Both forms open without sign-in (checked logged-out with curl).
- QR gotcha: rounded finder eyes or small round dots stop OpenCV reading the code; the poster keeps square eyes and 92% dots.

**Waiting on owner:**
- (done 2026-11-17) Approve the form questions: approved, clinic list added.
- (done 2026-11-17) Allow the Apps Script permissions.
- Gemini proofread of the form copy is still owed (quota ran out 2026-11-17).

---

### ✅ P02 — e-sijil by Apps Script

**Status:** done
**Completed:** 2026-11-17
**Started:** 2026-11-17
**Model:** Opus 5.5 · **Effort:** high for the certificate design, Sonnet 5.5 · medium for the script

**Plan for this phase:**
- [x] Certificate background (A4 portrait, batik theme, signature) built by `print/make_sijil.py` into `hi-tea/sijil/sijil-latar-A4.png` (Model: Opus 5.5 · high). Sample with a name: `hi-tea/sijil/_sijil-contoh-nama.png`.
- [x] (b254f61, run 2026-11-17) Add a required "No. Kad Pengenalan" short-answer question to the feedback form (after Nama penuh; validation regex `^\d{6}-?\d{2}-?\d{4}$`; help text: "Untuk dicetak pada sijil. Contoh: 900101-08-1234") through Apps Script on the existing form, and add it to `docs/forms.md`. The IC appears only on that guest's own PDF and in the response sheet, never on the site (Model: Sonnet 5.5 · medium).
- [x] (daf6775 + 519b733 `scripts/e-sijil.gs`, set up 2026-11-17) Apps Script: A4 Slides template with the background and a name box; on feedback submit fill the name, export PDF, email it; check the mail quota first (Model: Sonnet 5.5 · medium).
- [x] Test with the owner's own email first (Model: Sonnet 5.5 · low). Second test PDF checked: A4, name and IC placed right, email text flows on phones.

**Setup done (2026-11-17):** all four scripts ran in Apps Script "Untitled project" (azizakmal@moh.gov.my, Claude in Chrome /u/1); feedback trigger installed. Template "Templat e-Sijil Anugerah Gemilang 2026" is in PKPD BP/hi-tea, page set to A4 by hand (the Slides API ignores pageSize).

**Original spec:** Name box for the script: on an A4 portrait slide (595.28 x 841.89 pt) put the name text box at left 67.5 pt, top 279 pt, width 460 pt, height 57 pt, Cinzel bold, gold-light #f2d796 (dark-mode certificate, owner 2026-11-17), centred both ways, text = the guest's name in capitals; shrink the font from 22.5 pt for long names so it stays on one line. IC (owner 2026-11-17, "letak IC sekali"): a second text box at left 67.5 pt, top 334.5 pt, width 460 pt, height 19.5 pt, Source Sans 3 11.25 pt, #d9cfb8, centred, text "No. K/P: 000000-00-0000" (digits normalised to that dash format). Background = `hi-tea/sijil/sijil-latar-A4.png` uploaded to the Drive folder PKPD BP/hi-tea (it is NOT in this repo). Forms and the response sheet are on azizakmal@moh.gov.my; the Apps Script project that built them is "Untitled project" there. Mail quota: about 1,500 a day on that work account; read `MailApp.getRemainingDailyQuota()` before sending.

**Waiting on owner:**
- Gemini proofread of the e-sijil email and IC help text is owed (quota out until about 2026-11-23).
- (done 2026-11-17) Signer: Dr. Mohamad Noor bin Sairi, Pegawai Pergigian Daerah. Owner confirmed he agreed to his signature from `hi-tea/contoh sijil.jpeg` being used. The signature file stays in `hi-tea/sijil/`, never in this repo.

---

### ✅ P03 — Forms inside the site, in the batik design

**Status:** done
**Completed:** 2026-11-17
**Started:** 2026-11-17
**Spec:** specs/in-site-forms.md

**Model:** Opus 5.5 · **Effort:** medium (design on a settled look), Sonnet 5.5 · medium for the tests
**Owner choice (2026-11-17):** guests fill attendance and feedback ON the website, styled like the page, not in a Google tab. Answers must still land in the same Google Forms response sheet, so the e-sijil script is unchanged.

**Plan for this phase:**
- [x] Read each form's `entry.<id>` field ids (Apps Script `form.getItems()` ids, or the form's prefilled link) and the `formResponse` URL; put them in `SETTINGS` in `app.js` (Model: Sonnet 5.5 · low).
- [x] Attendance form on the page during `hadir`: nama penuh, klinik dropdown (7 clinics), emel; feedback form during `selepas`: three 1–5 ratings, comments, nama penuh, No. K/P, emel. Same labels and help text as `docs/forms.md` (Model: Opus 5.5 · medium).
- [x] Submit with `fetch(..., { method: "POST", mode: "no-cors" })` to `formResponse`; the response is unreadable, so validate on the page first (required fields, email, IC `^\d{6}-?\d{2}-?\d{4}$`), disable the button while sending, then show the thank-you text from the form. On a network error show a clear retry message and a link to the Google Form as the fallback (Model: Opus 5.5 · medium).
- [x] Tests in `tests/app.test.mjs`: validation rules, mode decides which form shows, button disabled while sending (Model: Sonnet 5.5 · medium).
- [x] Check at 375 px and desktop, then send one real test answer and see it in the response sheet (Model: Sonnet 5.5 · low).

**Depends on:** P02 bullet "Add No. Kad Pengenalan question" (the IC field id must exist first).

**Delivered:** `forms.js` + `forms.css`; the action card shows the attendance form 12 pm to 6 pm on 5 Dec and the feedback form after. Real test from the page: both rows reached the response sheet and the e-sijil email arrived. DONE-CHECK: PASS (A1 to A7). Gate: `anti-slop/gates/2026-11-17-in-site-forms.md`. Attendance help text no longer mentions the sijil (owner: the sijil name comes from the feedback form), on the page and in the Google Form.

**Waiting on owner:**
- (done 2026-11-17) Claude deleted the two UJIAN LAMAN test rows. Delete any rows from your own manual test before 5 Dec.

**Safeguards added (plain words):**
- If a guest double-taps Hantar, only one answer is sent (button disabled while sending).
- If the phone has no signal, the guest is told and nothing looks "sent" when it was not.

---

### ✅ P04 — e-sijil only for people who really came

**Status:** done 2026-11-17; live test A1 and A3 passed, DONE-CHECK: PASS (spec: specs/attendee-only-sijil.md)
**Started:** 2026-11-17
**Spec:** specs/attendee-only-sijil.md
**Model:** Sonnet 5.5 · **Effort:** medium (Apps Script + site), Opus 5.5 · medium for any copy
**Why (owner 2026-11-17):** a shared QR would let someone who did not come fill feedback and get a sijil.
**Owner choice (2026-11-17): A only** (a hall code can be passed on too). Send the sijil only when the feedback email or IC is also in the attendance tab. No approval step (owner 2026-11-17: "I don't have time to approve, just trust them"): an unmatched answer gets no sijil, only a short email saying their name is not in the attendance list and to contact the urus setia.
**Also (owner 2026-11-17): separate sijil for peserta and urusetia.** Decided (owner 2026-11-17: "just make a choice", then "just trust them"): a required "Peranan" choice (Peserta / Urus setia) on the attendance form, trusted as given. Whoever is in the attendance tab gets the sijil for the role they chose there, sent automatically. Urus setia sijil: SIJIL PENGHARGAAN, "atas sumbangan sebagai urus setia", own background.

**Plan for this phase:**
- [x] Spec with the owner's choice, `specs/attendee-only-sijil.md` (Model: Opus 5.5 · medium)
- [x] IC auto-format while typing on both forms: digits only, dashes added after 6 and 8 digits (871212080879 → 871212-08-0879), max 14 characters; test in `tests/forms.test.mjs` (Model: Sonnet 5.5 · medium, tiny, run here)
- [x] `scripts/create-forms.gs`: one-off `addAttendanceQuestions` adds required "No. Kad Pengenalan" (same rule as feedback) and "Peranan" (Peserta / Urus setia) to the attendance form, safe to run twice; update `docs/forms.md` (Model: Sonnet 5.5 · medium)
- [x] `scripts/e-sijil.gs`: in `onFeedbackSubmit`, look up the attendance answers (IC digits first, email as fallback); matched → sijil for the role chosen there; unmatched → short "tiada dalam senarai kehadiran" email, no sijil (Model: Sonnet 5.5 · medium; email copy Opus 5.5 · medium)
- [x] (run 2026-11-17; entry ids IC 718418112, Peranan 75149903) Run `addAttendanceQuestions` in Apps Script (Claude in Chrome, /u/1), read the two new entry ids, add both fields to `FORMS.attendance` in `forms.js` + tests (Model: Sonnet 5.5 · low)
- [x] (76d2e00 → 2573d52, run 2026-11-17) Owner 2026-11-17: no email on attendance. Emel dropped from `forms.js`, `buildAttendanceForm`, `docs/forms.md`; `removeAttendanceEmail` run in Apps Script; `findAttendee` matches IC digits only; spec A2 removed (Model: Opus 5.5 · medium, owner override)
- [x] A7: urus setia template built from the P05 background, A4 by hand, fitted; `sendTestUrusetia` PDF checked (Model: Opus 5.5 · medium, owner override)
- [x] (e396d8f, run 2026-11-17) A8: owner block list added. `onFeedbackSubmit` skips any IC listed in the Script property `BLOCKED_ICS` (no sijil, no email). The list lives only in Apps Script settings, never in this repo. Dry run in Apps Script: listed IC true, other IC false; temporary function removed (Model: Opus 5.5 · low)
- [x] A1, A3 (run 2026-11-17 19:17, owner said "ujian tu la tasknya"): on the live page, attendance with a synthetic IC typed as bare digits (page added the dashes), then feedback with the same IC → sijil PDF arrived in azizakmal@moh.gov.my; feedback with another IC → "kehadiran tidak ditemui" email, no sijil. All three test rows deleted from both response tabs; the owner's own rows left alone (Model: Sonnet 5.5 · low)

**Resume note (2026-11-17, later):** code, live site, Apps Script and both templates are done; attendance has no email, matching is by IC only. Only the owner's live test (A1, A3) is left, then re-run /done-check and mark P04 done.
Incident 2026-11-17: a mis-picked function ran `createForms` and made duplicate forms + sheet; all three trashed (Drive trash, created 13:18), live forms untouched. Finders now skip trashed files.

**Safeguards added (plain words):**
- Someone who fills feedback without confirming attendance gets no sijil, only a polite email to contact the urus setia.
- A guest is matched by IC digits only, typed with or without dashes (owner 2026-11-17 dropped the email question, so a wrong IC now means no sijil and the polite email).
- If the urus setia template is missing, the script stops and Google emails the owner, instead of sending the wrong sijil.
- Someone on the owner's block list gets no sijil and no email; their IC is kept in Apps Script settings only, so it never appears in this public repo.

**Waiting on owner:**
- Gemini proofread owed for the new Malay lines (attendance IC help, urus setia email, "tiada dalam senarai" email, now "No. Kad Pengenalan anda tidak ditemui"); quota out until about 2026-11-23.

### ✅ P05 — Redesign the e-sijil in real batik (peserta + urus setia)

**Status:** done
**Started:** 2026-11-17
**Completed:** 2026-11-17
**Commits:** 3f7ad21 → 1e0d647
**Model:** Opus 5.5 · **Effort:** medium (owner override: owner said "guna medium", 2026-11-17, for the new look normally tagged high)
**Owner 2026-11-17:** the script line "Nusantara Batik" under the venue looks hanging and odd, AND the whole sijil "doesn't look like batik theme". So this is a redesign, not a nudge. Two versions: peserta and urus setia.

**Plan:**
- [x] Redesign `print/make_sijil.py` + `print/sijil.template.html`: sogan parang cloth frame, pucuk rebung rows top and bottom, kawung field, kawung knots at the corners, a dark name plate edged in rebung, one parang band above the signature. Motifs are the website's own tiles. "Nusantara Batik" line removed: the cloth carries the theme. Name box (top 279 pt, h 57) and IC box (top 334.5 pt) unchanged (Model: Opus 5.5 · medium, owner override)
- [x] Urus setia version `sijil-urusetia-latar-A4.png`: SIJIL PENGHARGAAN, "Setinggi-tinggi penghargaan kepada", "atas sumbangan sebagai urus setia" (Model: Opus 5.5 · medium, owner override)
- [x] Both PNGs in `hi-tea/sijil/` and `hi-tea/` (Drive). Apps Script: code pasted at 1e0d647, `removeAttendanceEmail`, `refreshBackground` (new: swaps the peserta image in place, then fits), `setupUrusetiaTemplate`, A4 by hand, `fitUrusetiaTemplate`, `sendTestSijil`, `sendTestUrusetia`. Both PDFs checked in Gmail: A4, new batik, name and IC inside the plate (Model: Opus 5.5 · medium, owner override)

**Colour rework (owner 2026-11-17: colours not attractive, "especially the brown", wants gradients, then "gold and navy didn't match"):** sijil colours are now options in `THEMES` (`print/make_sijil.py --options` renders one small sample each). Owner picked **A, `emas-nila`**: gold frame flowing into navy, navy batik lines on the gold, gold glow on the navy field. Both PNGs re-rendered, `refreshBackground` + new `refreshUrusetiaBackground` run, `sendTestSijil` + `sendTestUrusetia` PDFs checked in Gmail (Model: Opus 5.5 · medium, owner override).

**Long names (owner 2026-11-17: "make sure kalau nama dia panjang still boleh muat"):** `nameFontSize` now fits the name into 380 pt between the kawung knots (Cinzel bold measured at 0.58 to 0.71 per letter; rule uses 0.75). Then (owner: "kenapa tak jadi 2 baris?") names that would print under 17 pt go on two lines at up to 16 pt, broken before BIN / BINTI / A/L / A/P (else nearest the middle). `sendTestLongName` (49 letters) PDF checked: two lines at 16 pt, clear of both knots and the IC. Build now also parses both `.gs` files (a broken `
` escape had blocked the Apps Script save).
Incident 2026-11-17 14:03: a mis-click hit Debug and ran `createForms` for 11 s; it made a Kehadiran form, Maklum Balas form and Respons sheet in My Drive root. All three moved to the Bin; the real ones in hi-tea untouched.

**Delivered:** urus setia template "Templat e-Sijil Urus Setia Anugerah Gemilang 2026" in PKPD BP/hi-tea. Previews: `hi-tea/sijil/_sijil-latar-A4-contoh-nama.png`, `_sijil-urusetia-latar-A4-contoh-nama.png`.

**Waiting on owner:**
- Look at the two test sijil in your inbox. Say if you want any change.
- Gemini proofread owed for "Setinggi-tinggi penghargaan kepada" and "atas sumbangan sebagai urus setia" (quota out until about 2026-11-23).
- Old previews in `hi-tea/sijil/` (`_sijil-contoh-nama.png`, `_pilihan-*.png`) are only for choosing; delete them if you like (Claude's recycle script cannot reach J:).

**Verified:** lint, 18 tests, build, file sizes green; full-size crops of frame, plate and band checked; both emailed PDFs viewed.

### ✅ P06 — Best Dress vote (one man + one woman, private top 5)

**Status:** done 2026-11-17; live, tested end to end with synthetic ICs
**Spec:** specs/best-dress-vote.md (agreed 2026-11-17)
**Model:** Opus 5.5 · medium (UI and the name-privacy parts), Sonnet 5.5 · medium for the scripts and tests

**Plan for this phase:**
- [x] Google Form "Undian Best Dress 2026": No. K/P, Lelaki, Perempuan (all required), built by `createVoteForm` in `scripts/create-forms.gs`, no response sheet; entry ids in `vote.js` (Model: Sonnet 5.5 · medium, handed down) 34a2dd5
- [x] Apps Script web app for the name search (`scripts/best-dress.gs`), deployed "Anyone", URL in `SETTINGS.voteSearchUrl`; answers `{"open":false}` outside 12.00 pm to 5.30 pm on 5 Dec (Model: Opus 5.5 · medium) dde6550, 313ca05
- [x] Page: vote card in `hadir` (`vote.js`, `forms.css`), tests `tests/vote.test.mjs` + vote state in `tests/app.test.mjs`; gate `anti-slop/gates/2026-11-17-best-dress-vote.md` (Model: Opus 5.5 · medium) 42fd777
- [x] Private sheet "Keputusan Best Dress 2026" (`scripts/best-dress-results.gs`) in PKPD BP/hi-tea, recount on every vote with a lock; tests `tests/best-dress-results.test.mjs` (Model: Sonnet 5.5 · medium, handed down) 3c83b0e
- [x] Test end to end with synthetic ICs (owner 2026-11-17), test rows deleted (Model: Sonnet 5.5 · low, run on Opus as a small task): test window via `VOTE_TEST_UNTIL`; 3 synthetic attendees + 4 votes (valid, same IC again, self-vote, non-attendee) gave exactly voters 2, Lelaki 1, Perempuan 2; new names reached search after the 5-minute cache; then all 4 votes, the 3 attendance answers and their sheet rows deleted, the property removed (search answers closed again), results recounted to 0
- [x] /done-check against the spec: PASS 2026-11-17 (Model: Opus 5.5 · medium)

**Links (owner account azizakmal@moh.gov.my):**
- Vote form: https://docs.google.com/forms/d/e/1FAIpQLSegopqOizhGqnmYCD3mqQ4dLvWvSzXXl0f4GbyO9ZQbgExziA/viewform (edit: https://docs.google.com/forms/d/16n1YbKrf86x8OvyghE68e6WHd-coj9Pc64R54tcKfl4/edit)
- Results: tab "Keputusan Best Dress" in the committee sheet "Anugerah Gemilang 2026 - Respons": https://docs.google.com/spreadsheets/d/1pTWOk27VrQiLWIl26x_NyeP2A3jHYPgm1LAOQl3zB_4/edit#gid=1634518637 (owner 2026-11-17 moved it there from a private sheet, now in the Drive bin; script property `BEST_DRESS_SHEET_ID` is left over and unused)
- Name search web app: deployment "Carian nama Best Dress", version 1. After editing `best-dress.gs`: Deploy > Manage deployments > edit > New version (keeps the URL).

**Safeguards added:**
- Names only appear after 3 letters, at most 10 at a time, only 12.00 pm to 5.30 pm on 5 Dec, and the reply never carries an IC (privacy by design).
- One vote per IC (the first), only guests on the attendance list count, self-picks and late votes are dropped, and a double tap sends once (idempotency).
- Two votes at the same moment cannot overwrite the results with an older count (lock).

**Sheet tabs renamed (owner 2026-11-17):** in "Anugerah Gemilang 2026 - Respons", "Form responses 1" is now "Kehadiran", "Form responses 2" is now "Maklum Balas". No script looks tabs up by those names (they find forms by title and the results tab as "Keputusan Best Dress"), so nothing broke. "Sheet1" was not opened or changed. Tab order (owner 2026-11-17, event order): Kehadiran, Keputusan Best Dress, Maklum Balas, Sheet1.
**Results tab look (owner 2026-11-17, "aku nak tengok Sonnet yang design", so built on Sonnet 5.5 as the owner's override of the design rule):** commit 7372d49. `writeResults` now builds the cells (`buildResultsGrid`, tested) and styles them (`styleResults`): navy and gold from the site, Lelaki and Perempuan side by side, a vote bar per name, rank 1 in bold gold, "Belum ada undi" when empty. The style runs on every recount because `sheet.clear()` wipes formatting. Previewed with synthetic names on a temporary "Contoh" tab (deleted); the owner got the screenshot.
**Full live test 2026-11-17 20:00 (owner asked for screenshots to show the committee):** with synthetic people (IC 99111114...), register on the phone-width page, remembered IC box, name search, vote, 4 valid votes counted in the real results tab (Hafiz 3, Izzat 1, Nurul 3, Siti 1). Everything removed afterwards: the synthetic answers in the attendance, feedback and vote forms (and the two earlier `UJIAN LAMAN` test answers that still sat in the forms), their rows in the "Kehadiran" tab, the `VOTE_TEST_UNTIL` property (search is closed again), the names cache, and the results tab recounted to 0. The owner's own attendance and feedback rows (IC 970718...) were left alone. Lesson: deleting a sheet row does not remove the form response that the matching reads, so test cleanup must delete the form responses too.
**Apps Script finished 2026-11-17 19:39:** the save that hung did complete; Code.gs has the new look and no preview function. `refreshBestDressResults` ran without error and the real tab now shows the navy and gold look with "Belum ada undi" in both blocks.

**Waiting on owner:**
- Gemini proofread of the vote copy (quota out until about 2026-11-23).
- Look at the vote card on your phone (`?mod=hadir`): wording and feel.

---

### ✅ P07 — Apps Script fixes from the 2026-11-17 audit, two sijil for urus setia, sheet look

**Status:** done 2026-11-17 (Opus 5.5 · medium)
**Specs:** specs/attendee-only-sijil.md (A7 changed, A9 to A12 new), specs/best-dress-vote.md (closes 6.00 pm), specs/sheet-look.md (new)
**Model:** Opus 5.5 · medium (owner's setting for this site; vote counts and sijil are expensive to get wrong; sheet look is design work), Sonnet 5.5 · low for the paste-and-deploy steps in Chrome
**Why (audit 2026-11-17, owner answers the same day):** the forms are public, so anyone could register from home and then vote or get a sijil; the "tidak ditemui" email could be sent to any address; leftover test votes could count; a second feedback gave a second sijil.

**Plan for this phase:**
- [x] Voting closes at 6.00 pm (9bd0868): `SETTINGS.voteClosesAt` in `app.js` (Date.UTC(2026, 11, 5, 10, 0)), `VOTE_CLOSES_AT` in `scripts/best-dress.gs`, comments and the vote state test in `tests/app.test.mjs`
- [x] (9bd0868, `isEventTime` in best-dress.gs) One shared "is this answer from 5 Dec, 12.00 to 6.00 pm" rule in the Apps Script project; use it for attendance rows in `findAttendee` (e-sijil.gs), `attendeeNames` (best-dress.gs) and the voter list in best-dress-results.gs, and for votes in `tallyVotes` (drop the VOTE_TEST_UNTIL path there). Tests in `tests/best-dress-results.test.mjs`
- [x] (1a03c67, `setupEventDayTriggers` in best-dress-results.gs) Attendance form closes itself at 6.00 pm on 5 Dec: a one-off timed trigger (`setAcceptingResponses(false)`), installed by a setup function that is safe to run twice. The page already stops showing it at 6.00 pm
- [x] (47e135e, scripts/sijil-records.gs) "Tidak ditemui" email: at most once per IC digits and per email, at most 30 a day (count kept in Script properties per date); every case logged to tab "Tiada dalam Senarai"
- [x] (47e135e) Urus setia gets two PDFs (peserta + urus setia) in one email; update `buildEmailBody` copy (Opus · medium; Gemini proofread owed)
- [x] (47e135e, kept in Script properties SIJIL_IC_*) One sijil set per IC: tab "Sijil Dihantar" (time, IC last 4, name, email, role). Same IC + same name again → skip; same IC + new name → resend with the new name, email says it replaces the earlier sijil. Use LockService so two quick submits do not both send
- [x] (1a03c67; a vote that finds the recount busy now skips, no error) Results recount by itself at 6.01 pm on 5 Dec (timed trigger), so a lock timeout during the rush cannot leave stale numbers
- [x] (47e135e, widths fixed in 6b61d77; run live, screenshot sent to the owner) Sheet look (`specs/sheet-look.md`): one function styles Kehadiran, Maklum Balas, Tiada dalam Senarai, Sijil Dihantar in the results tab's navy and gold (header, freeze, widths, banding, tab colour). Preview with a screenshot for the owner (Opus · medium, design)
- [x] (Code.gs = the five .gs files at 6b61d77; web app version 2 of the same deployment, URL unchanged; setupEventDayTriggers and styleCommitteeSheet run, no new permission asked) Paste into Apps Script (Claude in Chrome, /u/1, memory `apps-script-editor-save-patience.md`), redeploy the name search web app as a new version of the same deployment (URL must not change), run the setup functions, approve any new permission with the owner
- [x] (testFeedbackFlow with ICs 000000-00-0001/0002: urus setia pair, skip, replacement, one "tidak ditemui", one suppressed; then cleanUpTestFeedback; tabs empty, test keys gone, only TIADA_COUNT_2026-11-17 = 0 left, inert) Live test with synthetic ICs before the day is no longer possible for attendance matching (rows must be from 5 Dec). Test instead with the test functions in Apps Script and a dry run that passes a fake 5 Dec timestamp; then clean up every test response (memory `test-cleanup-form-responses.md`)
- [x] (a98a916, all PASS) /done-check for the three specs

**Waiting on owner:**
- Gemini proofread for new copy (quota out until about 2026-11-23).
- Done 2026-11-17 21:44 (owner: "ya padam"): every answer before 5 Dec deleted from the forms' Responses: Kehadiran 3 -> 0, Maklum Balas 4 -> 0 (the owner's own and the "Ujian Laman" tests), Undian 0. Sheet tabs were already empty. TIADA_COUNT_2026-11-17 removed, names cache cleared, results recounted. Temporary function removed from Code.gs.
- New Malay lines owed a Gemini proofread: urus setia email line "Dua e-Sijil anda dilampirkan...", replacement line "...menggantikan e-Sijil yang dihantar sebelum ini. Nama pada sijil mengikut maklum balas terbaru anda.", subject "(dikemas kini)", closed-form message "Pengesahan kehadiran sudah ditutup pada 6.00 petang, 5 Disember 2026. Terima kasih.", tab headers and notes in scripts/sijil-records.gs.

### ✅ P08 — Full rehearsal before the event (URGENT, owner 2026-11-28)

**Model:** Opus 5.5 · **Effort:** low (checks on settled code; step up to medium only if something fails)
**Goal:** prove check-in, vote, feedback and e-sijil work end to end on the live system, then leave it clean.
**Rules:** forms are FROZEN (no question changes). Apps Script runs on the work account
azizakmal@moh.gov.my (check the account chip before every Run; slot moves). Deploy only with clasp.
Close every tab. The owner must say yes in the chat before step 2 (it sends real form answers and one
email). Read `docs/event-day.md` section 3 and the memory note apps-script-live-deployment first.

- [x] 1. Pre-check (read-only, passed 2026-11-28: 111 tests, lint, build, site 200, search closed, 5 triggers, 0 responses x3): `npm test`, `npm run lint`, `npm run build`; live site 200; search answers
      `{"open":false}`; Triggers page has refreshNameList, onFeedbackSubmit, recountWhileVoting,
      closeAttendanceForm, recountAfterVoting; all 3 forms have 0 responses. (Opus · low)
- [ ] 2. Ask the owner: "OK to send test answers and one sijil email to <owner's email> now?" Wait for yes.
- [x] 3. (03:50 to 04:55 MYT, 28 Nov) Open a 1-hour test window: script properties `TEST_FROM` = now, `VOTE_TEST_UNTIL` = now + 1 h (MYT, ISO with +08:00).
- [x] 4. (passed 28 Nov) Send through the real forms (same entry ids as `forms.js`): check-ins "UJIAN LELAKI" (Lelaki) and
      "UJIAN WANITA" (Perempuan), test ICs 900101-08-0001 / 900101-08-0002. Within 1 minute: search
      `q=ujian&g=Lelaki` shows only UJIAN LELAKI, `g=Perempuan` only UJIAN WANITA.
- [x] 5. (passed 28 Nov: 1 and 1, repeat vote ignored) Send two votes. Voter IC ...0001 (UJIAN LELAKI): Lelaki = UJIAN LELAKI, Perempuan = UJIAN WANITA.
      Voter IC ...0002 (UJIAN WANITA): Lelaki = UJIAN LELAKI, Perempuan = UJIAN WANITA. Own-name picks are
      dropped, so within 2 minutes "Keputusan Best Dress" must show UJIAN LELAKI 1 and UJIAN WANITA 1.
      Then a second vote from IC ...0001 must change nothing.
- [x] 6. (passed 28 Nov, owner confirmed name; "tidak ditemui" email skipped) Send one feedback with IC 900101-08-0001 and the owner's email. The e-sijil PDF arrives
      (owner confirms in chat), name printed right. A feedback with an IC not checked in gets the
      "tidak ditemui" email instead (only if the owner agrees to a second email).
- [x] 7. (passed 28 Nov) Page check at 375 px (built-in browser, no sign-in needed): `?mod=sebelum`, `?mod=hadir`
      (warning before 12 pm shows), `?mod=selepas`; no console errors, no sideways scroll.
- [x] 8. (done 28 Nov; found: empty feedback ratings gave no message near the button, fixed in 4972e61) Owner phone test (owner, about 10 min): scan the QR on two phones (one iPhone if possible),
      check in, vote, send feedback. Report anything odd.
- [x] 9. (done 28 Nov 05:42: 4 check-ins, 3 feedbacks, 5 votes, 4 sijil records cleared; 0 responses x3, search closed) Clean up: run `clearAllTestData` (deletes test answers, sheet rows, sijil records, cache) and
      delete `TEST_FROM` / `VOTE_TEST_UNTIL`. Verify 0 responses in all 3 forms and search `{"open":false}`.
- [x] 10. Record the result here and in `docs/event-day.md` section 3; commit, push.

**Done 28 Nov (owner yes):** Security Scan green again (.gitleaks.toml allowlist, run 46072469418). Was: the weekly Security Scan is red: it flags a storage key name; the fix is
adding that name to the scan's allowlist. Needs the owner's yes. (Opus · low)

## Resume note (2026-11-17, second /close)

Nothing is in flight; P01 to P07 are done and live. Also shipped this session outside a phase: vote card waits for the web app before showing the form (c66edb1), hero title wider and medallion reaching the screen edges (1a12831, 2749ee9), attendance IC remembered on the phone for vote and feedback (99e8a70, spec remembered-ic.md), gold dust no longer doubles on tab return (ecdf89c), Malay comma test for the page scripts (77e59e0).
Every form response and sheet row from before 5 Dec is deleted (owner's own and tests); forms and tabs are empty.

Owner 2026-11-17 ("dismiss all"): the open items below were dismissed. Do not raise them again unless the owner asks:
- Gemini proofread of the new Malay lines (quota was out until about 2026-11-23).
- Phone look at `?mod=hadir` / `?mod=selepas`.
- Deleting "Sheet1" and the unused script property `BEST_DRESS_SHEET_ID`.

`/done-check` is PASS for attendee-only-sijil, best-dress-vote, in-site-forms, remembered-ic and sheet-look.

**Feedback from 2.00 pm (owner 2026-12-04, moved from 4.00 pm so guests who leave early get a sijil; first set 2026-11-21, picked "add below"):** on 5 Dec the feedback form also shows from 4.00 pm, in its own card under attendance and the Best Dress vote (`SETTINGS.feedbackOpensAt`, `pickEarlyFeedbackState` in app.js, `#maklum-balas` in index.html). At 6.00 pm the card goes and feedback becomes the main card, as before. `renderForm` takes a holder id; only the main card's form hides the instruction line. Tests in `tests/app.test.mjs`; gate `anti-slop/gates/2026-11-21-early-feedback.md` (Model: Opus 5.5 · medium).

**Committee test window (owner 2026-11-21, "so other ajk can test"):** e04db29 is live in Apps Script (version 3 of the active web app deployment, same URL). Script properties `TEST_FROM=2026-11-21T00:00:00+08:00` and `VOTE_TEST_UNTIL=2026-11-30T23:59:00+08:00` make attendance, votes and sijil inside that window count as if it were the event (`countedTimeRule` in best-dress.gs). Checked: `/exec?q=abc` answers `{"open":true}`. **Cleanup after 30 Nov, before 5 Dec:** delete both properties, delete the test form responses (attendance, feedback, vote) and their sheet rows, clear the `best-dress-names` cache, recount. Never touch the owner's own rows.

## Resume note (2026-11-27, audit fixes /close)

All 11 findings of the 27 Nov audit are fixed, tested (109 tests) and live (948b512 to ddb50be):
sijil claim keeps the role plus `clearSijilRecords`; phone name cache trusts replies for 60 s; one-minute
recount trigger (`recountWhileVoting`) replaces the per-vote trigger, short locks, sijil claim never lost
on a busy lock; remembered name shown with the IC ("Undi sebagai NAMA (K/P berakhir dengan 1234)");
pre-12 pm warning on the attendance form; test window stops counting once VOTE_TEST_UNTIL passes;
curtain fallback after 3 s; feedback form moves (not redrawn) at 6 pm; form ids kept in script
properties; Best Dress card says "ditutup" from 6 pm to midnight. Web app version 7 (same URL).
`setupBestDressResults` was run as the work account; Triggers page checked: refreshNameList,
onFeedbackSubmit, recountWhileVoting, closeAttendanceForm, recountAfterVoting.

Repo made PUBLIC on 27 Nov (owner yes): private Pages stopped when GitHub billing failed. Pages re-created
(branch main, root), CI green again.

Owed: weekly Security Scan red since 23 Nov. Gitleaks flags `IC_STORE_KEY = "anugerah2026-ic"` in
remembered-ic.js, a localStorage key name, not a secret. The fix (an allowlist entry in `.gitleaks.toml`
for `anugerah2026-(ic|nama)` in remembered-ic.js) waits for the owner's yes.
(Done 28 Nov: Security Scan green again, run 46072469418.)

## Resume note (2026-12-03, /close)

Nothing in flight. Shipped outside a phase, both live:
- Tentatif: "Anugerah Klinik Terbaik (5 kategori)" became "(7 kategori)" in `index.html:181` (c594f0f).
  The committee changed the count (owner, 3 Dec). Checked the whole repo (`kategori`, "Klinik Terbaik",
  `print/`, `specs/`, the forms): no other line carries that number. Live check: page shows 7, "(5 kategori)" gone.
- `origin` switched from SSH to https (`https://github.com/azizakmal97/anugerah-gemilang-2026.git`,
  owner-approved), because `git push` from Claude's shell failed with `Permission denied (publickey)`:
  no ssh-agent in that shell (`SSH_AUTH_SOCK` empty) and no `Host github.com` block in `~/.ssh/config`.
  The credential now comes from `gh auth setup-git` (`credential.https://github.com.helper`). Verified:
  `git fetch origin` and `git push origin main` both work; remote at b67bb36.

Next session: the comment at `index.html:155` still says the tentatif is the AJK Protokol document received
17 Nov, and the category count now differs from that document on the owner's word. Leave it unless the owner asks.

Memory added: `owner-asks-how-not-do-it.md` (owner rule, 3 Dec), `push-blocked-ssh-in-claude-shell.md`,
`gate-exit-1-on-soft-warn.md` (`scripts/check-file-sizes.mjs` exits 1 on soft warns; only exit 2 / 🛑 HARD
FAIL is a real breach, and CI accepts exit 1).

## Resume note (2026-12-05, event day, /close)

Nothing in flight. Shipped outside a phase, all live and checked:
- "Bukan Ahli" added to "Klinik atau unit" (owner: partners of staff can be voted and get a sijil).
  In `forms.js` `CLINICS`, `scripts/create-forms.gs` `CLINICS` and `docs/forms.md`. The live Google Form got
  the choice from `addMissingClinics` (create-forms.gs, safe to rerun). The same entry id is kept, so no
  `forms.js` id change. Tested end to end: a site submit landed in Kehadiran with "Bukan Ahli".
  Order matters: add a choice to the Google Form BEFORE the site shows it (no-cors send drops unknown values).
- `clearAllTestData` now also empties "Sijil Dihantar" and "Tiada dalam Senarai" (test updated). Ran it at
  11.38 as azizakmal@moh.gov.my: every response tab empty, vote answers 0, results recounted.

Next session: after the event, read the Kehadiran / Maklum Balas counts and the sijil send log for the owner.
