# Design System Manager

**English** · [Español](README.es.md)

A front-end prototype of a dashboard for managing a design system: browse components, audit inconsistencies, collect requests and look at adoption. It is built for designers and front-end developers who want a reference interface or a starting point. All data is mock data bundled in the repo, and state is saved in your browser's localStorage. Nothing connects to a real design system or backend.

![Dashboard of the Design System Manager with metric cards, filters and component cards](media/01-dashboard.png)

---

## Contents

- [What you get](#what-you-get)
- [A tour](#a-tour)
- [Quickstart](#quickstart)
- [Routes](#routes)
- [What's in this repo](#whats-in-this-repo)
- [Known limitations](#known-limitations)
- [Credits and license](#credits-and-license)

## What you get

- **Component dashboard** (`/dashboard`): grid with version and usage stats, filters by platform, category and status, and the header search, which filters the grid.
- **Component detail** (`/component/:id`): variant preview with prop controls (variant, size, disabled, loading) on a generic button, docs tabs, per-platform code snippets, version timeline and comments kept in memory.
- **Audit** (`/audit`): inconsistency list you can filter by severity. "Fix All" marks the auto-fixable issues as resolved and saves that in localStorage.
- **Requests** (`/requests`): multi-step wizard, voting and status tracking, with similar-component suggestions.
- **Analytics** (`/analytics`): adoption charts, most-used components, coverage and a dependency view.
- **Issues, contributions and docs** (`/issues`, `/contributions`, `/docs`): extra mock views.
- **Chat** (`/`): a rule-based assistant with `/` commands. It does not use an LLM.

## A tour

### Dashboard

Four metric cards, filters by platform, status and category, and a grid of component cards with version, issues and usage.

### Audit

Severity filters, issue cards with a suggested fix, project coverage bars and a heatmap placeholder.

![Audit page with severity filters, issue cards and project coverage](media/02-audit.png)

## Quickstart

Requires Node.js 20.19+ or 22.12+, the versions Vite 7 supports.

```bash
npm ci
npm run dev
```

Vite prints a local URL (by default `http://localhost:5173`). Other commands:

| Command | Description |
| --- | --- |
| `npm run dev` | Dev server |
| `npm run build` | Type-check with `vue-tsc` and build to `dist/` |
| `npm run preview` | Serve the built app |

## Routes

| Route | Description |
| --- | --- |
| `/` | Chat |
| `/dashboard` | Component dashboard |
| `/component/:id` | Component detail |
| `/issues` | Issues |
| `/contributions` | Contributions |
| `/audit` | Inconsistency audit |
| `/requests` | Request workflow |
| `/analytics` | Adoption analytics |
| `/docs` | Docs |

## What's in this repo

```
src/
├── components/   # chat, common, layout, charts, ui
├── data/         # Mock data
├── pages/        # Main views
├── router/       # Routes
├── services/     # localStorage helper
├── stores/       # Pinia stores
└── types/        # TypeScript interfaces
```

Stack: Vue 3, Vite, TypeScript, Tailwind CSS v4, Vue Router, Pinia, Chart.js with vue-chartjs and Lucide icons. `vercel.json` rewrites every path to `index.html` for single-page hosting.

## Known limitations

- The data is mock data. Analytics, alerts, notifications and the dependency view do not read real usage.
- On the audit page, "Run Full Audit", "Export PDF" and "Generate Report" only simulate work and produce no file. The file heatmap is a visual placeholder.
- Prop controls only act on one generic button preview.
- The links in the mock data point to placeholder domains (`example.com`, `avatar.example`) or to Figma files that do not exist (`figma.com/file/...`).
- Part of the UI text is in Spanish: the chat, the request wizard and the "Modo Chat" button in the header.
- Fonts load from Google Fonts, avatars from `i.pravatar.cc` and some images from `placehold.co`, so some assets need internet access.

## Credits and license

By [Sho](https://github.com/johanvillalbab). Released under the [MIT License](LICENSE), which covers the whole repository. Dependencies keep their own licenses.
