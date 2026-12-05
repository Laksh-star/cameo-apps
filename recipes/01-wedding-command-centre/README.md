# Cameo #01: Wedding Command Centre

> One planner for the wedding's guests, muhurtham-day run sheet, vendor payments and seating. Lives about 90 days, then retires.

| | |
| --- | --- |
| **Moment** | Planning a wedding, from the first guest list to the last vendor payment |
| **Lifespan** | ~90 days |
| **Cast** | 1–2 organisers per family |
| **Build time** | ~30 minutes |
| **Built with** | Claude (published as a Claude artifact) |
| **Season** | Wedding season, roughly November to February |
| **Languages** | English, Telugu, Hindi (switch anytime; what you type stays as typed) |

## 1. The moment

Every family planning a wedding rebuilds the same thing from scratch: a guest list in one spreadsheet, the muhurtham-day timings in a WhatsApp message, vendor advances in a notebook, and seating on the back of an envelope. Generic event apps want an account, a subscription and a guest-facing website. This needs none of that. It needs one screen the organisers trust for three months.

## 2. The cast

- **Organiser:** adds guests, tracks RSVPs, keeps the run sheet, records payments, seats people.
- **Everyone else:** sees nothing. This is a planning tool, not an invitation site.

## 3. The data

| Data | Sensitive? | Where it lives |
| --- | --- | --- |
| Guest names, side, RSVP, headcount, optional phone | Personal | Claude version: your own private storage in your Claude account. Standalone version: this browser only |
| Run sheet: times, events, who's responsible | No | Same |
| Vendor names, amounts agreed and paid, due dates | Financial | Same |
| Tables and who sits where | No | Same |

Phone numbers are optional. Leave them out if you don't need them in the app.

## 4. The prompt

See [`prompt.md`](prompt.md). It rebuilds this app in Claude or any AI coding tool. Change the details in `[[...]]` first.

The build from the demo is in [`app/index.html`](app/index.html): one file, no dependencies beyond Google Fonts. Opened on its own (outside Claude), it saves in your browser.

## 5. The residue: what to keep

When the wedding is done, from **Settings → Your data**:

- **Backup (.json):** everything, restorable into the app later if you ever need it.
- **Guest list (.csv):** opens in Excel or Google Sheets. Useful for thank-you notes and the next family function.

Keep both with the wedding photos, not in the app.

## 6. The exit

- [ ] Download the backup and the guest list (Settings → Your data)
- [ ] Check the final vendor balances read "Settled"
- [ ] Press **Delete all my data** (Settings → When the wedding's over)
- [ ] If you published your own copy, delete or unshare it

## Demo

Demo clip: coming with the series launch on 1 Jan 2027.

## Variations

- **Engagement or upanayanam:** same planner, fewer vendors. Rename the run sheet events.
- **Destination wedding:** add a "Travel" field to guests (arrival, pickup, room).
- **Both families together:** in the Claude version each person's data is private to them. For a shared planner, ask Claude to switch storage to a shared document with edit access for the organisers.
