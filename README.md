# FreiRechnung

> **A simple, free web tool that turns the invoice you already have into a German E-Rechnung — and reads the E-Rechnungen you receive.**
> No login. No account. No server. You bring your own API key — OpenRouter or Google Gemini — it lives only for one task, and then it is gone.

---

![FreiRechnung — main page](docs/screenshot-main.png)

## What it does

**Task 1 — Make an E-Rechnung from a PDF or photo**

1. Upload a PDF or an image of an invoice (paper, Word, another tool — whatever you already use).
2. Choose your AI provider — OpenRouter or Google Gemini — and enter your API key. It is kept in session storage only and dropped when the task is done.
3. AI reads the invoice into an editable form, with every item in its place.
4. Anything mandatory that is missing from the original is flagged with a warning — you fill it in.
5. When everything is OK, generate the e-invoice: **ZUGFeRD by default, XRechnung on request.**

**Task 2 — Read an E-Rechnung**

1. Upload an XRechnung XML or a ZUGFeRD PDF.
2. The app reads it in the browser and shows it as a normal, readable invoice.
3. Download it as a PDF. No AI, no API key needed.

## Why this exists

Since 1 January 2025 every business in Germany must be able to **receive** e-invoices. Issuing them becomes mandatory from 1 January 2027 (above €800,000 turnover) and from 1 January 2028 for all domestic B2B. Small businesses — freelancers, sole proprietors, GbRs — usually have a system already: paper, a Word document, a small tool they have used for years. Retyping an invoice risks mistakes. This tool meets them where they are: the invoice they already made becomes the e-invoice, with a human checking every field first.

An E-Rechnung is a structured, machine-readable file meeting EN 16931 — in practice XRechnung (pure XML) or ZUGFeRD (PDF with embedded XML). A plain PDF is not an e-invoice.

## How it works (the important part)

- **The AI reads, the code decides.** The model returns structured JSON (seller, buyer, line items, VAT, totals). The app's own code checks that the totals add up and that every mandatory EN 16931 field is present, and only then builds the XML. **The model never writes XML directly.**
- **Your key, your session.** Your API key — OpenRouter or Google Gemini — is entered in the app, stored in `sessionStorage` only, and dropped the moment a task is completed. A new task means entering the key again. Nothing is kept in local storage, cookies, or any server — because there is no server.
- **Free models:** OpenRouter (default) uses `nvidia/nemotron-3.5-super-vl:free` — a vision model built for document intelligence — with fallback `google/gemma-4-31b-it:free`. Free-tier limits: 20 requests/minute, 50 requests/day on a fresh account (1,000/day after a one-time $10 credit purchase; credits are not spent on free models). Google Gemini uses `gemini-3.5-flash-lite` on its free tier — free key from Google AI Studio, no card needed.
- **Privacy note:** free model endpoints may log prompts. Fine for converting your own invoice in a demo — for real customer invoices, use a paid model with a no-training provider.

## Tech

React + Vite + Tailwind CSS, hosted as a static site on Vercel (Hobby plan, free). The browser calls OpenRouter or Google Gemini directly. PDF pages are rendered to images in the browser with pdf.js. See [TECH.md](TECH.md) for the full choices and [STRUCTURE.md](STRUCTURE.md) for the file layout.

## Run it locally

No build step — the app is a single file. Open `index.html` in your browser (or serve the folder with `python3 -m http.server` and open http://localhost:8000).

Get a free API key — OpenRouter at https://openrouter.ai/keys, or Google Gemini at https://aistudio.google.com/app/apikey — no credit card needed for either.

## Disclaimer

This tool checks format and completeness. It is not tax or legal advice, and it does not file taxes. Your Steuerberater stays responsible for tax questions.

## Project name — decided 24 Dec 2026: **FreiRechnung**

The other two names were considered and set aside:

| Name | Why |
|---|---|
| **FreiRechnung** | "Frei" = free and freelancer. Short, German, says who it is for. |
| **RechnungWandler** | "Invoice converter". Plain German, describes exactly what it does. |
| **e-rechnung-lite** | Plain and searchable, English-friendly, says it is the light version. |

Check the name is free on GitHub (and as an npm/Vercel name) before creating the repo.

---

*Built by Samir Osman Mohamed Ali — 20 years IT administration, now building for the German market. This project is also a public record of following Germany's E-Rechnung mandate as it happens.*
