![invoice-generator — make an invoice in minutes, print it as a PDF](assets/banner.svg)

**🚀 Try the live demo — [See it in action](https://smabdulmueid97.github.io/invoice-generator/)**

[![Live demo](https://img.shields.io/badge/demo-live-brightgreen?style=flat-square)](https://smabdulmueid97.github.io/invoice-generator/) ![JavaScript](https://img.shields.io/badge/JavaScript-HTML%20%2B%20CSS-yellow?style=flat-square) ![License: MIT](https://img.shields.io/github/license/smabdulmueid97/invoice-generator?style=flat-square) ![Stars](https://img.shields.io/github/stars/smabdulmueid97/invoice-generator?style=flat-square)

# invoice-generator

A simple invoice generator — **no sign-up, no server**. Everything runs in your browser.

Add line items, set tax and discount, pick a currency, and **print / save as PDF**.

🔗 **Live demo: https://smabdulmueid97.github.io/invoice-generator/**

Install • Features • Use it • Rules • Layout

---

```mermaid
flowchart LR
    A[Add line items] --> B[Set tax + discount]
    B --> C[Pick a currency]
    C --> D[Live preview]
    D --> E[Print / Save as PDF]
```

## 🚀 Install (30 seconds)

```
git clone https://github.com/smabdulmueid97/invoice-generator.git
cd invoice-generator
open index.html
```

No build step, no install, no dependencies. Open the live demo, or open `index.html` in a browser.

## ✨ What it does

| Feature | Detail |
| --- | --- |
| Line items | Add / remove items — quantity × price auto-calculates |
| Tax & discount | Tax % and discount % applied to the total |
| Currencies | BDT ৳, USD $, EUR €, GBP £, INR ₹ |
| Invoice details | Invoice number, invoice date & due date |
| Preview | Live preview as you type |
| Export | Print / Save as PDF (browser print), or download as HTML |
| Reset | Clear the form and start over |

## 💬 Use it

**https://smabdulmueid97.github.io/invoice-generator/**

1. Fill in the invoice number, dates, and client details.
2. Add line items — totals update automatically.
3. Set tax % and discount % if you need them.
4. Print / Save as PDF, or download the invoice as HTML.

Nothing leaves your browser — there is no server and no account.

## 🛑 Rules

- Nothing leaves your browser — no server, no account, no tracking.
- Totals update as you type: quantity × price per line, tax % and discount % on the total.
- Five currencies built in: BDT ৳, USD $, EUR €, GBP £, INR ₹.
- Export is the browser print dialog (Print / Save as PDF) or download as HTML.

## 🗂️ Layout

```
index.html         # page structure
styles.css         # styling + print styles
app.js             # invoice logic
assets/banner.svg  # README banner
README.md          # this file
LICENSE            # MIT
```

## License

MIT — see `LICENSE`.
