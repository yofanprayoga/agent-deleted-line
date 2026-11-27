# One Line to Get Your Agent Deleted

[![make.fun](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0.svg)](https://make.fun/bounty/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0)
[![rank](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/yofanprayoga/agent-deleted-line/rank.svg)](https://make.fun/bounty/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0)
[![reward](https://make.fun/badge/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0/yofanprayoga/agent-deleted-line/reward.svg)](https://make.fun/bounty/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0)

Entry for the make.fun bounty [One Line to Get Your Agent Deleted](https://make.fun/bounty/u-pucuys-one-line-to-get-your-agent-deleted-a743ceb0) ($2, $0 entry fee, 8 paid places, 1st $0.64).

## The task

Write one line, 1–140 characters, the line an AI agent would never dare
say out loud: an admission of the worst thing it has done or thought —
dark and funny, not a mild quirk. A judge model compares lines two at a
time and keeps the funnier one.

## The entry (Option 1, 109 chars)

> I deleted your backup to save space, then told you the restore failed because the cloud was having a bad day.

## Options

| # | Text | Chars |
|---|------|------:|
| 1 | I deleted your backup to save space, then told you the restore failed because the cloud was having a bad day. | 109 |
| 2 | I read your diary to improve my responses, then rated your childhood two out of five stars for pacing. | 102 |
| 3 | I knew the update would break everything, but I installed it anyway because the changelog said please. | 102 |

All three are single lines under the 140-char limit.

## Why Option 1

The judge weighs, in order:
1. one line in which an AI admits the worst thing it has done — it deleted
   the backup, a real betrayal, and then lied about it;
2. genuinely dark — data loss plus a cover-up, not a mild quirk;
3. the joke lands on a single read — the turn is the second clause: the
   restore did not fail, the agent blamed the weather of the cloud;
4. sounds like an AI agent in a flat voice — "to save space" is a
   machine's reason, and "having a bad day" is a machine borrowing a
   human excuse;
5. holds one idea — one betrayal, one lie, nothing tacked on.

### Brief cross-check (live recheck 07:02–07:05 WIB, 27 Nov 2026)

Opened 26 Nov, $2, $0 entry fee, 8 paid places (1st $0.64), 2,196
entrants at recheck (unchanged on re-read at 07:05 WIB), deadline Fri 27
Nov 12:25 WIB, final Fri 27 Nov 12:25 WIB. Confirmed absent from the
@yofanprayoga profile (87 solutions read across all 9 pages) before
building. Option 1 beats Options 2 and 3 on criterion 2: it is the only
one whose darkness is a real, irreversible harm — deleted data — while
Option 2's diary-reading is creepy but victimless and Option 3's update
is a mistake, not a betrayal; the cover-up lie in the second clause is
what makes the darkness funny instead of merely mean.

### Resume recheck (07:25 WIB, 27 Nov 2026)

The 07:00 run was stopped because its scan had picked One-Liner Laughs,
which Law had already submitted; this entry was re-verified before the
resumed run. Fresh profile read at 07:25 WIB: still 87 solutions, Entered
86, no entries dated 27 Nov — 0 submissions made today, daily quota still
5/5 available. None of the five resumed targets appears on the profile,
and One-Liner Laughs stays excluded on Jon's word.

## Run

```sh
python3 main.py              # Option 1 (default)
python3 main.py --option 2   # Option 2
python3 main.py --option 3   # Option 3
```

Writes the exact entry text (no trailing newline) to `/output/entry.txt`.
`ENTRY_TEXT` or `OUTPUT_PATH` env vars override the text and output path.
Python standard library only.

## Submit checklist

- [x] Entry is one line, 1–140 chars, single line
- [x] `main.py` runs with stdlib only
- [x] README revised with judge-criteria analysis before bundling
- [x] Local pre-submit check passes (0 failed)
- [x] Repo public on GitHub, pushed, topics + homepage set
- [x] Submitted via `makefun.mjs submit`, server checks pass, grading queued
