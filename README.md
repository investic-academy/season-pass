# Investic Season Pass · Season 1 landing page

One static file, `index.html` (Thai, mobile first). No build step and no dependencies apart from Google Fonts.

**Live:** https://investic-academy.github.io/season-pass/

**Status: draft.** Pink dashed boxes and the banner at the top mark missing information. Do not share the link with customers until they are gone.

## Update the page
Edit the `CONFIG` block near the end of `index.html`, then commit to `main`. GitHub Pages redeploys by itself.

| Key | What to put | If blank |
|---|---|---|
| `inbox` | Facebook page chat, set. All sign-up buttons open it, and the admin replies with the Google Form link | placeholder, buttons do nothing |
| `discord` | Discord invite link, set | placeholder, button does nothing |
| `seatsPremium`, `seatsVip` | Real early bird seats left, `'20'` to `'0'`. Update after every sale | placeholder |
| `webOpen` | Date the season system opens | placeholder |
| `replayUntil`, `replayFree` | Replay rights for Premium / Free | placeholder |
| `extraCost` | Sentence about AI plan and VPS cost | placeholder |
| `liveTime`, `batchB`, `batchC`, `batchD` | Live time, course batch dates | shows "จะแจ้งอีกครั้ง" |

Early bird prices switch to regular prices at 00:00 on 1 Jan 2027 (Thai time), or per pack as soon as its seats value is `'0'`. The Google Form has its own prices and must be changed separately.

## Before launch
1. Fill `CONFIG` until the draft banner disappears.
2. Delete the `<meta name="robots" content="noindex">` line.
3. Test the sign-up and Discord buttons on a phone.

## Rules
- Prices, dates and rewards come from the Season 1 offer kept by the Investic team. Ask before changing any of them here.
- Payment is bank transfer through a Google Form that the admin sends by Facebook inbox. The page collects no personal or payment data.
- This repository is public: never commit bank details, customer data or keys.

## Custom domain (optional)
Set it under Settings → Pages → Custom domain, and add a DNS `CNAME` record pointing to `investic-academy.github.io`. The path `academic.investic.ai/investic-school` is a separate site and is not changed by this repository.
