# Milestone_CSV[README_milestone_gravel_product_automation.md](https://github.com/user-attachments/files/24003781/README_milestone_gravel_product_automation.md)
# Milestone Gravel Product Automation – From CSV Export to Clean Product Pages

This project takes a **raw product CSV export from Milestone Trucks** (straight out of WooCommerce)
and turns it into **clean, consistent, ready-to-publish product pages** – without you having to
manually touch every description, heading, or meta field.

Think of it like this:

> You export a CSV from the site → this tool cleans it, structures it, and prepares it for re‑import
> or for use in automated workflows (like n8n) — while following your SOP exactly.

No guessing. No rewriting. No “AI got creative and broke the formatting.”

---

## 🔍 What Problem This Solves (In Plain English)

Right now, Milestone has:
- A bunch of gravel & stone products
- Each product has long descriptions, HTML, meta, images, city-specific details, etc.
- Updating these by hand is slow, error‑prone, and annoying

This project solves that by:
- Reading the **Akron / city CSV export** (or any similar export)
- Normalizing and cleaning the data
- Enforcing a strict SOP (Standard Operating Procedure)
- Preparing everything for safe updates back into WooCommerce or via API

So instead of hand-editing 200+ products, you let the automation do the heavy lifting.

---

## 🧠 What the Tool Actually Does

When you feed it a CSV export, the system:

1. **Reads the CSV**  
   Uses a workflow (e.g. n8n) or a Node script to load the rows.

2. **Normalizes the data**  
   - Cleans field names (`Name`, `﻿ID`, `Description`, etc.)  
   - Groups all `Meta:` fields under a clean `meta` object  
   - Splits the `Images` column into a usable list of image URLs

3. **Validates each product**  
   - Checks there is a title, description, and location info  
   - Checks there are at least 4 images (per SOP)  
   - Throws clear errors when something is missing

4. **Prepares each product for transformation**  
   - Extracts city and state from the product name or meta  
   - Flags things like “Driveway Gravel” vs other materials  
   - Keeps all existing HTML and formatting intact

5. **Outputs clean product objects**  
   These can then be:
   - Turned back into a CSV for WooCommerce import, **or**
   - Sent through an n8n workflow to update products via API

The system is built to be **strict and predictable**, not creative.

---

## 🧱 Suggested Repo Structure

You can structure the GitHub repo like this:

```text
milestone-gravel-product-automation/
│
├── README.md                   # This file
│
├── workflow/
│   ├── n8n-workflow.json       # Exported n8n workflow (Milestone Product Updater – SOP Pipeline)
│   └── notes.md                # Any notes about nodes, config, or API usage
│
├── transformer/
│   ├── normalize.js            # Code that cleans/normalizes CSV rows
│   ├── validate.js             # Code that enforces basic SOP checks
│   └── (future) more modules   # e.g. city extraction, tables, branding, etc.
│
├── sop/
│   ├── MASTER_SOP.md           # Human-readable SOP for how products must look
│   └── sop_guardrails.json     # Machine-readable rules (no rewriting, min 4 images, etc.)
│
└── csv-samples/
    ├── AkronCSV.csv            # Example export from the site
    └── sample_output.csv       # Example of what a processed CSV might look like
```

You don’t have to have all these files on day one – this is just the “home base” layout.

---

## 🚀 How You’ll Use This (Big Picture)

1. **Export a CSV** from WooCommerce (e.g. Akron products).  
2. **Drop the CSV into this repo** under `csv-samples/` OR upload it to n8n.  
3. **Run the workflow / script**, which:
   - Parses the CSV
   - Normalizes and validates each row
   - Gets data ready for SOP‑compliant updates
4. **Review the output** (either JSON items in n8n or a new CSV).  
5. **Only after review** → push changes back to staging / production.

Nothing updates the live site until a human has looked at it.

---

## 🧑‍💻 Who This Repo Is For

- **You (Kel)** – so you have a clean, documented home for this whole system.  
- **Future devs / automation folks** – so they can see how the CSV turns into structured product data.  
- **“Folks at home”** – so if someone non-technical looks at this, they see:  
  > “Oh, this takes product exports from Milestone and cleans them up according to the rules.”

They don’t need to know n8n, Node, or HTML to understand that.

---

## 🧭 Next Steps

Once this repo exists on GitHub, you can:

- Commit your current `Milestone Product Updater – SOP Pipeline.json` into `workflow/n8n-workflow.json`
- Add example CSVs into `csv-samples/`
- Start dropping JS modules (like the normalize logic) into `transformer/`

This gives you a **single source of truth** for:
- The SOP
- The workflow
- The data shape
- The automation logic

And from there, we can keep tightening it up.
