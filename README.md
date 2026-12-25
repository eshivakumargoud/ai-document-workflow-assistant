# FlowDesk — Document Workflow Assistant

A frontend prototype for organizing document text and generating structured summaries, action items, quality reviews, and presentation outlines.

> Portfolio project built with React, TypeScript, and Vite. This repository is a frontend prototype; see **Limitations** before describing its capabilities.

## Features

- Document, spreadsheet, and presentation source library
- Add custom source text and search files
- Generate summary, action items, quality review, and presentation outline drafts
- Export source content and generated draft as TXT
- Responsive workspace layout

## Tech stack

- React
- TypeScript
- Vite
- Lucide React icons
- CSS

## Getting started

### Prerequisites

- Node.js 18+
- npm

### Install and run

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

### Production build

```bash
npm run build
npm run preview
```

## Project structure

```text
src/
  App.tsx       # Main application and interactions
  main.tsx      # React entry point
  style.css     # Responsive application styling
index.html      # Vite HTML entry point
vite.config.ts
tsconfig*.json
```

## Limitations

- Drafts use deterministic local templates; the app is not connected to Claude or another model.
- The prototype does not connect to Google Workspace, Microsoft 365, or Claude Cowork.
- It does not parse or edit native DOCX, XLSX, or PPTX files.
- Data is held in local React state and resets on refresh.

## Roadmap

- [ ] Add secure Google Workspace OAuth and API integration
- [ ] Add Microsoft Graph integration with least-privilege permissions
- [ ] Add server-side DOCX, XLSX, and PPTX parsing
- [ ] Add secure model calls through a backend proxy
- [ ] Add source citations, audit logs, and approval steps

## Security and privacy

- Do not commit API keys, access tokens, passwords, or private user data.
- Keep future third-party API credentials on a backend; do not expose secrets in browser code.
- Use least-privilege permissions for any future workspace integrations.

## License

MIT. See [LICENSE](LICENSE).

## Portfolio note

This project demonstrates frontend implementation and workflow design. Be transparent about which features are implemented locally and which integrations remain future work.
