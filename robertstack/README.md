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

## Safety

`111-progress-report`, `verify-claim`, and `traffic-light-report` only report. They never post, delete, or change records.

`sheets-safety` and `drive-template-letters` may change a sheet or a letter copy. They never post to accounting systems without Robert's OK. They never share, send, or delete without his OK, except his standing rule for an exact duplicate PBe line.

## License

MIT. See [`LICENSE`](./LICENSE).
