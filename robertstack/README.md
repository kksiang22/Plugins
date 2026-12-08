# robertstack

Robert's finance-team workflows for Grok Bot: short Manglish reports and safe, OK-before-post habits.

## Install

```bash
/add-plugin robertstack
```

## Skills

| Skill | Use it when |
|---|---|
| [`111 Progress Report`](./skills/111-progress-report/SKILL.md) | Robert types "111", or asks for a progress update or a weekly review. Writes a short Manglish status report. |
| [`Sheets safety`](./skills/sheets-safety/SKILL.md) | A bot is about to write to or delete from a Google Sheet, such as the PBe bank sheet or salary records. |
| [`Drive template letters`](./skills/drive-template-letters/SKILL.md) | An HR letter is made from a Google Drive template. Copy, fill, and show Robert the draft before anyone sends it. |
| [`Verify a claim`](./skills/verify-claim/SKILL.md) | A bot checks another bot's work, such as a Bukku post, a PBe delete, or a claim like "posted" or "matched". Read-only. |
| [`Traffic light report`](./skills/traffic-light-report/SKILL.md) | Finance Manager or Alfred needs a review: one 🟢/🟡/🔴 call, up to 7 asks, and one Action Required line. |
| [`Decision log`](./skills/decision-log/SKILL.md) | A bot posts, deletes, or matches something on its own without waiting for Robert's OK. Every such action leaves one checkable log row. |
| [`Explain the variance`](./skills/explain-the-variance/SKILL.md) | A number moved more than 20% or more than RM5,000 against last month or budget. Find the cause before reporting it. |
| [`Learn Robert's rules`](./skills/learn-robert-rules/SKILL.md) | During the monthly bot review, list rules Robert keeps repeating and propose them as memory or skills for his approval. |
| [`Internal UI design`](./skills/internal-ui-design/SKILL.md) | Mock up or build an internal web screen (accounts payable, then attendance, then claims). One Ramp-like design system; Robert approves the look before real data. |

## Safety

`111-progress-report`, `verify-claim`, `traffic-light-report`, `explain-the-variance`, and `learn-robert-rules` only report or propose. They never post, delete, or change records or bots. `learn-robert-rules` waits for Robert's approval before any bot change.

`internal-ui-design` only sets the look of an internal screen. A static mockup is approved before any production page changes. It never posts, deletes, or changes books.

`sheets-safety` and `drive-template-letters` may change a sheet or a letter copy. `decision-log` adds one new row per action and never edits or deletes old rows. They never post to accounting systems without Robert's OK. They never share, send, or delete without his OK, except his standing rule for an exact duplicate PBe line.

## License

MIT. See [`LICENSE`](./LICENSE).
