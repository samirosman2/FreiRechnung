# Week 1 — what to build first

Goal for the end of week 1: **a public GitHub repo with a live Vercel page where anyone can upload an E-Rechnung and read it as a normal invoice.** No AI yet — Task 2 first, because it needs no key, no model and no account, and it already proves the idea.

## Checklist

- [ ] **Pick the name** (see README.md — FreiRechnung, RechnungWandler or e-rechnung-lite). Check it is free on GitHub first.
- [ ] **Create the public repo** on GitHub with the README draft, a `.gitignore` (node_modules, dist, `.env*`), and the MIT licence.
- [ ] **Scaffold the app:** `npm create vite@latest` → React, then add Tailwind CSS. Confirm `npm run dev` works.
- [ ] **Language shell:** language switch (Arabic / English / German) with `dir="rtl"` for Arabic, and the three locale files started.
- [ ] **Upload dropzone:** drag-and-drop + file picker; accept `.xml`, `.pdf`, `.png`, `.jpg`. Show the file name and size; reject anything else with a plain message.
- [ ] **Task 2 — parse and show:** `parseEInvoice.js` with `fast-xml-parser`; render seller, buyer, line items, VAT, totals and due date as a readable invoice. Handle a broken file with a plain error, not a crash.
- [ ] **Task 2 — download:** a "Download as PDF" button that saves the readable invoice.
- [ ] **Sample files:** add `public/samples/sample-xrechnung.xml` (use an official XRechnung test file) so anyone can try Task 2 without having an invoice handy.
- [ ] **Deploy to Vercel:** connect the GitHub repo, Hobby plan, static output. Push to `main` and confirm the live page loads.
- [ ] **Test on a real file:** convert one real XRechnung end to end on the live page and check the numbers match the XML.

## Done when

- The repo is public and the live page opens on a phone and a laptop.
- A stranger can upload the sample XRechnung and download a readable PDF without signing in, without a key, and without instructions.

## Week 2 preview (do not start yet)

- Task 1: PDF-to-image rendering with pdf.js, the OpenRouter call with `config.js` model IDs, strict-JSON extraction, and the editable review form with missing-mandatory warnings.
- Add `public/samples/sample-invoice-de.pdf` and a photo sample for Task 1 testing.
