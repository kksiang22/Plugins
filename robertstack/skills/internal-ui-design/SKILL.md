---
name: internal-ui-design
description: "Use when mocking up or building any internal web screen, accounts payable first, then attendance, then claims. One design system; Robert approves a static mockup before real data or production pages."
---
# Internal UI design

One design system for every internal web system. Accounts payable is the worked example (Bills, Suppliers). Attendance and claims reuse the same shell with their own main object and People in place of Suppliers. Stack: Node/Express, plain HTML, Tailwind, and [Basecoat UI](https://basecoatui.com) (shadcn look, no React).

The approved reference is v5. Read it before drawing a screen, and match it.

- [Home](references/redesign-v5-home.html) · [screenshot](references/redesign-v5-home.png)
- [Work list](references/redesign-v5-bills.html) · [screenshot](references/redesign-v5-bills.png)
- [Approved, Post blocked](references/redesign-v5-bills-approved.html) · [screenshot](references/redesign-v5-bills-approved.png)

The HTML loads Tailwind from `https://cdn.tailwindcss.com` and does not load Basecoat. Do the same for a mockup. Use Basecoat only for controls the reference does not draw (selects, dialogs, menus); install from the Basecoat docs and restyle them to the tokens below. The reference `.btn` is custom. It is not Basecoat's `.btn`.

## Workflow

Mock up first. Build a static HTML page with fake data, screenshot it, and get Robert's OK on the look before wiring real data or changing a production page. No build prompt and no plan until that sample is approved.

## Look

White, calm, Ramp-like, very few words. Labels are 1–3 words. No helper sentences. Few borders and dividers. Lots of whitespace.

## Tokens

Exact values from the v5 `<style>` and Tailwind config. Later rules in that stylesheet win.

- Background `#FFFFFF`. Sidebar `#F5F4F1`. Subtle surface `#F7F6F4` (`sand`).
- Text `#1A1919`. Secondary `#5F5B58`. Muted `#8A8581`. Border `#E8E5E1`. Stronger line `#D6D2CD`.
- Lime `#E4F222` only on the main primary action (Upload) and on Posted/done pills. Lime text on the logo mark is the same `#E4F222`. Nowhere else.
- Amber for a needs-attention count: label and number `#9A6700`, arrow `#B0853A`. The amount under it stays muted.
- Red for overdue and failed checks: `#C0392B`. Overdue dot `#D8503F`.
- Pass check: icon `#1F7A3A` on a `#E9F5EC` circle. Fail check: icon `#C0392B` on `#FCEEEC`, plus a short reason.
- Font Inter, with `cv11` and `ss01`. Body 14px / line-height 1.5. Secondary 13px (due dates). The reference also uses 13.5px for the company switcher, field labels, timestamps, and pills. Page title 36px, semibold, line-height 1.15, letter-spacing -0.025em. Big stats 52px, semibold, line-height 1, same tracking. Numbers are tabular, letter-spacing -0.005em.
- Horizontal page margin 48px (`px-12`). Header top padding 40px (`pt-10`). Ordinary section gaps 24–32px (`mt-6` 24px, `mt-7` 28px, `gap-8` 32px). Home separates the title, the numbers, and recent activity with 56px (`mt-14`).
- Sidebar 232px, `px-3 py-6`, right border `#E8E5E1`. Nav items 40px tall, radius 8px, 18px icons, 4px apart. Active: white, `#1A1919`, medium, ring `0 0 0 1px #E8E5E1`. Inactive: `#5F5B58`. Settings sits 24px below the rest.
- Buttons 40px tall, radius 9px, padding 0 18px, 14px medium, gap 8px. Primary action: lime fill, `#1A1919` text, semibold. Approve: fill `#1A1919`, white text. Reject: text only, 14px medium `#5F5B58`.
- Post on the approved reference uses `.btn-solid`. Enabled fill is `#1A1919` with white text. Disabled: background `#EFEDEA`, text `#A9A49F`, reason 12.5px `#C0392B` under the button. An unused `.btn-post` outline (white, 1px `#1A1919`; disabled text `#B3AEA9`, border `#E1DDD8`, background `#FBFAF9`) is in the CSS. Follow the solid button the approved screen renders.
- Stat hit area radius 14px, hover `#F7F6F4`, no card border. Queue rows 72px tall, radius 10px, selected row `#F7F6F4`. Document sheet radius 4px, shadow `0 0 0 1px #ECE9E5, 0 10px 30px rgba(26,25,25,0.06)`, zoom control 36px circle at the bottom right.
- Pills: fully rounded, plain grey `#F3F1EE`, text `#5F5B58`, no dot. The file sets height 26px, then overrides it to 28px, 13.5px medium, padding 0 12px. Match 28px so screenshots match v5. Posted: `#E4F222` background, `#1A1919` text. Rejected: grey background, `#A8332A` text.

## Layout

At most about 6 top-level nav items: Home, the main object, Payments, Suppliers or People, Reports, and Settings at the bottom. Anything else is a tab on the page. A small company switcher (32px, 13.5px, `#5F5B58`) sits under the logo.

Home is 3–4 big clickable numbers, one red overdue line only when something is overdue, and at most 4 recent-activity rows.

A work list is a split view. The queue on the left shows name, a small due date (red `#C0392B` and medium when overdue), amount, and a pill, with at most 3 filter chips (36px, full radius; active chip `#1A1919` with white text). The detail on the right has a large document preview with zoom, 4 key fields, then stacked checks: a green tick, or a red cross and a short reason.

## Actions

Show only the button for the next step. Approve and Post are separate steps. Post appears only after approval. When any check fails, Post is disabled and a tiny red reason says why. Reject is a text button. A destructive or financial action is never one click from the list. It lives on the detail, after the checks.

## Checklist

1. The sample is static HTML with fake data, and a screenshot is attached.
2. Real data is unwired, production pages are unchanged, and there is no build prompt or plan until Robert approves the look.
3. Labels are 1–3 words. There are no helper sentences.
4. Colors, type, radii, sidebar width, and spacing match the tokens above.
5. Lime is only on the one primary action and on Posted/done pills.
6. Top-level nav is within about 6 items. Extra destinations are tabs. The company switcher is under the logo.
7. Home has 3–4 numbers, an overdue line only when needed, and at most 4 activity rows.
8. A work list is a split view: at most 3 chips, a preview with zoom, 4 fields, and stacked checks.
9. Only the next step is a button. Post is absent until approval, and disabled with a red reason when a check fails. Reject is text. Money and deletes are not one click from the queue.
