# File and structure plan

Draft layout for the public repo. One responsibility per file; nothing here needs a server.

```
<project-name>/
├── README.md                 # the draft in this folder
├── TECH.md                   # tech choices (this folder)
├── WEEK-1-CHECKLIST.md       # what to build first
├── index.html                # Vite entry; trilingual shell (ar / en / de)
├── package.json
├── vite.config.js
├── tailwind.config.js
├── vercel.json               # static output; no functions
├── .gitignore                # node_modules, dist, .env* — never commit a key
├── public/
│   ├── locales/
│   │   ├── ar.json           # Arabic strings (RTL)
│   │   ├── en.json
│   │   └── de.json
│   └── samples/
│       ├── sample-invoice-de.pdf      # test input for Task 1
│       ├── sample-invoice-photo.jpg   # test input for Task 1
│       └── sample-xrechnung.xml       # test input for Task 2
└── src/
    ├── main.jsx
    ├── App.jsx               # task switcher: Task 1 / Task 2, language switch
    ├── config.js             # ONE place for the model IDs (primary, fallback, router)
    ├── i18n.js               # language loading, RTL switch for Arabic
    ├── components/
    │   ├── UploadDropzone.jsx    # drag-and-drop + file picker, PDF or image
    │   ├── ApiKeyPrompt.jsx      # key entry; explains session-only + drop rule
    │   ├── ExtractProgress.jsx   # what the AI is doing, step by step
    │   ├── ReviewForm.jsx        # editable form, all items in place
    │   ├── MissingFieldWarning.jsx # mandatory item missing → warning + field
    │   ├── InvoicePreview.jsx    # readable invoice before generating
    │   ├── ReadableInvoice.jsx   # Task 2 result view
    │   └── DownloadButton.jsx    # ZUGFeRD PDF / XRechnung XML / readable PDF
    ├── lib/
    │   ├── openrouter.js     # POST to OpenRouter chat completions; key from sessionStorage
    │   ├── gemini.js         # POST to Gemini generateContent; key from sessionStorage
    │   ├── pdfToImages.js    # pdf.js: render PDF pages to images for the vision model
    │   ├── extract.js        # prompt + strict JSON schema for invoice fields
    │   ├── validate.js       # totals add up? mandatory EN 16931 fields present?
    │   ├── zugferd.js        # build ZUGFeRD: PDF + embedded XML
    │   ├── xrechnung.js      # build XRechnung XML from the reviewed form
    │   ├── parseEInvoice.js  # Task 2: parse XRechnung / ZUGFeRD XML in the browser
    │   ├── readablePdf.js    # Task 2: render the parsed invoice as a downloadable PDF
    │   └── sessionKey.js     # set / get / drop the key; drop on task complete
    └── styles/
        └── index.css         # Tailwind + print styles for the readable invoice
```

## Data flow

**Task 1 — PDF/image to E-Rechnung**

```
upload → pdfToImages (PDF pages → images) → openrouter (image + JSON schema)
  → extract (strict JSON) → validate (totals + mandatory fields)
  → ReviewForm (user edits, fills missing mandatory items)
  → validate again → zugferd / xrechnung (XML built in code)
  → download → sessionKey.drop()
```

**Task 2 — E-Rechnung to readable PDF**

```
upload XML or ZUGFeRD PDF → parseEInvoice (XML parsed in the browser)
  → ReadableInvoice (human-readable view) → readablePdf → download
  (no AI call, no key needed)
```

## Rules the structure enforces

- **Model IDs live in `config.js` only.** Free models rotate; swapping one means changing one line.
- **No key ever touches disk.** `sessionKey.js` is the only module that reads the key, and only from `sessionStorage`. No `localStorage`, no cookies, no analytics.
- **The model never writes XML.** `zugferd.js` and `xrechnung.js` take the reviewed form data, never model output directly.
- **Validation is code, not a prompt.** `validate.js` is plain arithmetic and field checks (totals add up, mandatory fields present). A failed check blocks generation and shows the field in the user's language.
- **Task 2 has no AI dependency.** It works with no key at all, so it is the first thing to build and the easiest to demo.
- **Samples ship in the repo.** Anyone cloning it can run both tasks immediately with the files in `public/samples/`.
