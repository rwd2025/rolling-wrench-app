RWD Invoice + Two Clock Add-On

What this includes:
- Two independent clocks: Start / Pause / Stop
- Add clock labor directly to invoice
- Invoice, Quote, and Work Order builder
- Save Draft and Save Final
- Saved document history using localStorage
- Text customer using phone SMS link
- Email customer using mailto link
- Print / Save as PDF through browser print
- Export backup JSON

How to add to existing BA001:
1. Copy the folder rwd_invoice_clock_addon into your repo.
2. Add a button on your BA001 home screen that links to:
   ./rwd_invoice_clock_addon/index.html
3. Commit and upload to GitHub Pages.

Important:
- This saves to the phone/browser using localStorage.
- For permanent cloud sync across devices, wire STORE_KEY functions in app.js to Supabase later.
- This add-on does not replace your existing app. It is made to drop in beside it.
