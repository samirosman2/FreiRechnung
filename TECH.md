# Tech choices

Stack: the tools Samir already knows. Nothing exotic, nothing that needs a server.

## Frontend

| Choice | Why |
|---|---|
| **React + Vite** | Samir's stack; fast dev server, small build, huge ecosystem. |
| **Tailwind CSS** | Same stack as his other projects; RTL support for Arabic via `dir="rtl"` on the Arabic locale. |
| **Vercel, Hobby plan** | Free, no expiry for a static site. `vercel.json` with static output only — no serverless functions, so there is no function timeout to hit. Deploy from GitHub: push to `main` = live. |
| **No backend, no database, no login** | The public tool stores nothing. Accounts, archive and reminders come later with the SaaS stage (Supabase then). |

## AI layer — OpenRouter or Google Gemini, called from the browser

- **Endpoint:** `POST https://openrouter.ai/api/v1/chat/completions`, `Authorization: Bearer <key>`, key read from `sessionStorage` at call time.
- **Primary model:** `nvidia/nemotron-3.5-super-vl:free` — vision model, 1M context, built for document intelligence (OCRBench v2 rank 2/33; used in production for receipt-to-JSON).
- **Fallback:** `google/gemma-4-31b-it:free` — also takes images. Use it if the primary returns a 404/429 or is retired.
- **Last resort:** `openrouter/free` — OpenRouter picks a free model that fits the request.
- **Google Gemini (second provider):** `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`, key as the `?key=` query parameter, key read from `sessionStorage` at call time. Model: `gemini-3.5-flash-lite` — Google's replacement for the retired `gemini-2.5-flash` (brand-new keys got a 404 on it). Free key from Google AI Studio (https://aistudio.google.com/app/apikey), no card needed; free tier.
- **Limits (checked 24 Dec 2026):** 20 requests/min; 50 requests/day on a fresh account, 1,000/day after a one-time $10 credit purchase (credits are not spent on free models). Free models rotate — that is why the model ID lives in `config.js` only.
- **Privacy:** free endpoints may log prompts (NVIDIA logs session data on the free endpoint). Acceptable for a demo where the user converts their own invoice. The SaaS stage must switch to a paid model with a no-training provider for real customer invoices, and the app must say so.

## How the model is asked — strict JSON, never free text

Send the invoice page image(s) plus a system prompt and a strict JSON schema. The model answers with JSON only; anything that is not valid JSON is a failed extraction and the user is told to retry.

```json
{
  "seller":    { "name": "", "address": "", "taxId": "", "vatId": "", "iban": "" },
  "buyer":     { "name": "", "address": "", "vatId": "" },
  "invoiceNumber": "", "issueDate": "", "supplyDate": "", "dueDate": "",
  "currency": "EUR",
  "lineItems": [ { "description": "", "quantity": 0, "unitPrice": 0, "vatRate": 0 } ],
  "totals":    { "netTotal": 0, "vatTotal": 0, "grossTotal": 0 },
  "vatBreakdown": [ { "rate": 0, "net": 0, "vat": 0 } ],
  "paymentTerms": "", "notes": ""
}
```

Fields the model cannot find come back as `null` — never guessed. `validate.js` then checks:

1. Every line item has description, quantity, unit price and VAT rate.
2. Line nets add up to `netTotal`; net + VAT = gross; VAT breakdown matches the line items.
3. Mandatory EN 16931 fields are present (seller/buyer name and address, invoice number, issue date, supply date, totals, currency, VAT breakdown — plus the §19 Kleinunternehmer note when no VAT is charged).
4. Anything missing or not adding up blocks generation and is shown as a warning on the exact field in the review form.

## PDF and XML handling (all in the browser)

| Job | Library / approach | Note |
|---|---|---|
| Render PDF pages to images | `pdfjs-dist` (pdf.js) | For the vision model; 150–200 dpi is enough for invoices. |
| Read a ZUGFeRD PDF | `pdfjs-dist` + embedded-XML extraction | The XML lives in the PDF as an attachment; parse it with `fast-xml-parser`. |
| Parse XRechnung XML | `fast-xml-parser` | No AI needed for Task 2. |
| Build XRechnung XML | `xmlbuilder2` from the reviewed form | Template per EN 16931; validate against the official XRechnung test files during development. |
| Build ZUGFeRD | `pdf-lib`: take a rendered invoice PDF, attach the XML | ZUGFeRD = PDF + embedded XML. Generate the PDF from the reviewed data, then attach. |
| Download a readable PDF (Task 2) | `pdf-lib` or print CSS → browser print-to-PDF | Render the parsed invoice as a clean page and let the user save it. |
| Validation during development | Official KoSIT XRechnung validator / ZUGFeRD validator (external) | Run generated files through the official validator before every release; in-app validation is rule checks only, not a Schematron run. |

Evaluate these libraries at build time — if one does not fit, swap it, but keep the rule: **the model returns JSON, code builds the XML.**

## Key handling — the rule, in code

```js
// sessionKey.js — the only module that touches the key
set(key)    // sessionStorage.setItem('or-key', key)
get()       // sessionStorage.getItem('or-key')
drop()      // sessionStorage.removeItem('or-key') — called on every task completion
```

- Never `localStorage`, never cookies, never a `.env` file with a real key, never a key in the repo.
- The key input explains in one line: "Your key is used for this task only, then deleted. Get a free key at openrouter.ai/keys or aistudio.google.com/app/apikey."
- Rate-limit errors (429) and missing-key states get a plain-language message in Arabic, English or German, not a raw API error.

## Languages

- UI, validation messages and help in Arabic (full RTL), English and German from day one.
- The invoice document itself is issued in German, as customers and the Finanzamt expect, with an optional English courtesy copy.
- `public/locales/{ar,en,de}.json` holds every string; no hard-coded UI text in components.

## Later (SaaS stage, not this build)

- Supabase (EU region): auth, database, file storage — for accounts, sending, reminders, 8-year archive, DATEV/CSV export.
- Paid OpenRouter model with a no-training provider for customer invoices.
- Peppol sending, bank import, advisor read-only access — only if users pull.
