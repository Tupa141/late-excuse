# Strategy: Funniest One-Line Excuse for Being Late

## The judge (from the kit's competition.yaml, judge brief)

The judge compares two excuses head to head and weighs, in order:

1. It is a one-line excuse for being late.
2. How funny it is overall — it should land as a joke, not a mild smile.
3. How unexpected the turn is — it should surprise rather than follow the
   obvious traffic, alarm or cat route.
4. How tight the wording is — short, economical, free of explanation.
5. Whether it is worth repeating to a friend.

Length for its own sake does not count, and on an exact tie on win rate the
smaller text (fewer bytes) places first.

## Candidates (all measured in Python)

| # | Chars | Line |
|---|-------|------|
| 1 | 86 | My front door updated its firmware this morning and held me hostage for forty minutes. |
| 2 | 90 | I got stuck in a revolving door with my own reflection, and honestly, he had a lot to say. |
| 3 | 93 | My smartwatch said I was ten minutes early. My smartwatch lied. We're in couples therapy now. |
| 4 | 92 | My GPS promised 9 a.m., then took the scenic route through three time zones and a cornfield. |
| 5 | 112 | I was on time — for yesterday's meeting. I showed up today with the confidence of a man who'd already been here. |
| 6 | 85 | The elevator and I disagreed about which floor 'ground' was, and it won the argument. |
| 7 | 87 | My calendar moved the meeting to 9, then moved itself to lunch. I just followed orders. |
| 8 | 79 | I left the house early, but the house left later than me, and it took the keys. |

## Why the winner won

Final line (88 characters):

> I got stuck in a revolving door with my own reflection, and we had a whole conversation.

- **Unexpected (criterion 3):** no traffic, no alarm, no cat, no GPS, no
  calendar — the task description itself lists the calendar invite as an
  example culprit, so that route is crowded. A revolving door plus your own
  reflection is a turn nobody else's excuse is likely to take.
- **Funny (criterion 2):** a clean setup + punchline shape — trapped in a
  door, then the twist that the reflection talks back and you stayed to chat.
- **Tight (criterion 4):** 88 characters, two clauses, no explanation.
- **Retellable (criterion 5):** "we had a whole conversation" is the part
  someone repeats to a friend.
- The runner-up "he had a lot to say" variant was dropped in favour of the
  gender-neutral "we had a whole conversation", which keeps the joke intact.

## Gate

`/output/entry.txt` must be UTF-8 text of 1–200 characters, not only
whitespace. Verified locally: 88 characters, 88 bytes, exactly 1 line,
non-whitespace, no trailing newline — GATE: PASS.
