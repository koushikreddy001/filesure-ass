# Company Search Website

A Netlify-ready company search dashboard built with HTML, CSS and JavaScript.

## Deploy to Netlify

1. Extract the ZIP.
2. In Netlify, choose **Add new site → Deploy manually** and deploy the extracted `company-search-website` folder.
3. The site is static, and the optional Gemini assistant uses a Netlify Function.

## Add the 600 company records (required)

The CSV upload control has been removed as requested. Put your CSV data in:

`data/companies.csv`

Keep the header row and use these columns:

- `company_number`
- `name`
- `old_name` (optional)
- `state`
- `incorporated_date`
- `status`
- `paid_up_capital_inr`

The website automatically loads this file. It supports common alternate column names such as `company_name`, `cin`, `incorporation_date`, and `paid_up_capital`. Dates can be `YYYY-MM-DD` or `DD-MM-YYYY`.

After replacing `data/companies.csv`, redeploy the folder to Netlify. All matching records are displayed; there is no four-record limit or pagination. Search is case-insensitive and checks any part of the company name, old name, or company number, with typo-tolerant matching.

## Optional Gemini AI setup

The website works without Gemini. Without an API key, the AI tab uses its built-in basic assistant.

To enable Gemini securely:

1. Open your site in Netlify.
2. Go to **Site configuration → Environment variables** (or **Project configuration → Environment variables** in the current Netlify UI).
3. Add an environment variable named `GEMINI_API_KEY` and paste your Gemini API key as its value.
4. Redeploy the site so the Netlify Function receives the variable.

The API key is stored server-side in Netlify and is not included in the browser JavaScript. Do not paste a private API key into `app.js` or the website HTML.

## Features

- Search by company name, old name, or company number; case-insensitive, partial and typo-tolerant.
- Microphone search (browser support and microphone permission required).
- Name and paid-up-capital sorting; status, state, capital-range and incorporation-date filters.
- Displays every matching record in the results grid.
- AI Assist, General Notes and New Record are mutually exclusive tabs; only the selected tab content is shown.
- Company details popup with Edit Details and Add Note tabs. Saving either closes the popup.
- CSV export.
- Browser-local storage for edits, notes and newly added records.

## Data storage note

The source CSV is deployed as a static file. Changes made in the website are stored in each visitor's browser (`localStorage`), so edits are not shared between users or devices and are not written back to the CSV. For shared multi-user editing, connect a database/backend in a later step.
