# Prompt: Cameo #01, Wedding Command Centre

Copy everything below the line into Claude or your AI coding tool. Replace each `[[...]]` first, or leave the sample values and change them later in the app's Settings.

---

Build a single-page web app: a **Wedding Command Centre** for one family planning one wedding. It will be used for about 90 days and then retired.

**Wedding details (editable in a Settings tab):** bride [[Ananya]], groom [[Karthik]], date [[2027-02-12]], muhurtham time [[10:42]], venue [[Sri Lakshmi Gardens, Hyderabad]], currency symbol [[₹]].

**Header:** the couple's names large, the date, muhurtham time and venue underneath, and a countdown of days to the wedding. Design it like a [[Telugu]] wedding invitation: [[kumkum red]] band, [[turmeric yellow]] accents, a strip of [[mango-leaf toranam]] across the top. Below it, four summary tiles with progress bars: confirmed guests (headcount of "coming" vs invited), run-sheet items done, amount paid to vendors (with balance due), and guests seated.

**Five tabs:**
1. **Guests:** add form (name, side: bride's / groom's / both, RSVP: coming / yet to reply / not coming, number of people, optional phone). Table with search and filters by side and RSVP. Tapping the RSVP pill cycles it. Edit or delete each guest in a dialog, including which table they sit at.
2. **Muhurtham day:** the run sheet. Add form (time, event, who's responsible). List sorted by time with large times, a "done" checkbox, and edit/delete. Highlight the row at the muhurtham time and mark the next item not yet done.
3. **Vendors & payments:** totals for agreed, paid and balance. Add form (vendor, what for, amount agreed, paid so far, balance due date). Each vendor shows a paid bar, the balance and due date (red when overdue), a "Mark fully paid" button, and edit/delete.
4. **Seating:** add tables (name, seats). Show guests who are coming but have no table, each with a picker to seat them. Show each table as a card with seats used vs capacity (flag when over) and who's at it.
5. **Settings:** the wedding details form; "Your data" with Download backup (.json), Download guest list (.csv), Copy backup, Restore from backup (file picker), Load sample wedding, Start fresh; and a "When the wedding's over" panel with the exit steps and a **Delete all my data** button behind a confirmation.

**Languages:** a switch in the header for [[English, Telugu and Hindi]]. Translate every label, button and message. Leave the data people type exactly as typed.

**Sample data:** open with a full, believable sample wedding (about 20 guest groups across both sides, 11 run-sheet events from mangala snanam to reception, 8 vendors with partial payments, 6 tables) and a note saying it's sample data, with a "Start fresh" button.

**Storage:** [[If built as a Claude artifact: save each person's data privately to their own account. Otherwise: save in the browser's local storage.]] Always offer the backup download and restore.

**Constraints:**
- Works well on a phone: tables become stacked rows, forms stack, nothing scrolls sideways.
- Light and dark themes both readable.
- No accounts, analytics, ads, or any feature not listed above.
- All confirmations and edit forms are in-page dialogs, not browser pop-ups.
- Treat everything people type as text, never as HTML.

When you're done, list what the app stores and how to delete it.
