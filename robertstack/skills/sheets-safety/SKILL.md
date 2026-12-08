---
name: sheets-safety
description: "Use before any bot writes to or deletes from a Google Sheet, such as the PBe bank sheet or salary records."
---
# Sheets safety

Use before any bot writes to or deletes from a Google Sheet, such as the PBe bank sheet or salary records.

## Steps
1. Read the current range before you write. There is no check for someone else editing at the same time, and the last write wins.
2. Write only the cells you need.
3. Use UNFORMATTED_VALUE to check that numbers are numbers, not text.
4. Re-read after writing and confirm the cells match what you meant to write.
5. Row deletes cannot be undone. Never delete a PBe row without Robert's OK.
6. The only exception is his standing rule for an exact duplicate line (same date, reference, and amount). Delete that row, then tell him what you did.
7. Never clear whole ranges.
