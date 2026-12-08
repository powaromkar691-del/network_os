# NetworkOS

A privacy-first dashboard that analyses your LinkedIn data export and turns it into structured relationship and opportunity insights. Everything runs in your browser.

> **Status:** prototype. Core analysis views work; see [Known issues](#known-issues).

## The problem

A LinkedIn network is a long, unstructured list. NetworkOS reads the official data export and helps answer: who in my network is relevant to my goals, who should I follow up with, and which companies and domains am I connected to?

## Features

- Upload the LinkedIn export ZIP; CSV files are extracted automatically
- Connection classification by domain and priority scoring
- Opportunity engine with a career-goal mode
- Mentor and company intelligence (scores and a company map)
- Message review and relationship pipeline
- Profile audit
- Local, rule-based network copilot
- Dedicated privacy view

## Privacy

NetworkOS does not scrape LinkedIn and does not send messages. The ZIP is processed client-side. A source search of `src/` finds no `fetch`, `XMLHttpRequest` or other network calls.

## Tech stack

React 19 · Vite · Tailwind CSS 4 · JSZip · ESLint

## Project structure

```
src/
  views/      page-level views (dashboard, connections, opportunities, company, pipeline, ...)
  components/ shared UI (cards, charts, lists)
  services/   scoring engines (opportunity, mentor, company)
  lib/        CSV parsing, ZIP handling, normalisation, analytics, scoring
  data/       rules and sample data
```

## Getting started

```bash
npm install
npm run dev      # development server
npm run build    # production build
npm run lint
```

Request your data export from LinkedIn, then upload the ZIP in the app. Sample data is included for trying the interface.

## Known issues

- Production build must be verified on a case-sensitive file system (see issue tracker).
- Lint reports a few unused variables.

## Author

Omkar Powar · [LinkedIn](https://www.linkedin.com/in/omkarpowar1/)
