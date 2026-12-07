# Technical documentation

## Public build

| File | Purpose |
| --- | --- |
| `index.html` | Standalone application with inline JavaScript, CSS and app content. |
| `favicon.svg` | PetCare site icon. |
| `.nojekyll` | Serves the Pages artifact directly. |
| `assets/` | README branding and screenshot evidence. |
| `docs/` | Product, user and technical documentation. |

React 18 and ReactDOM load as browser scripts, and htm supplies template rendering. The application keeps customer and admin screens in the same HTML entry point. It uses browser-local state for accounts, profiles, appointments, payments, settings and assistant history. Regional content is curated in the application. Location detection, when authorised, selects a nearby supported city without a live weather service. Receipt actions build image-based A4 PDFs and print views on the client.

GitHub Pages serves the root of `main`. No package installation, API backend or database is configured. Keep the hosted entry point and relative favicon path intact. For a deployment update, verify the proposed changes on a branch, then review the Pages deployment and open the public HTTPS URL after authorised merge.

## Manual smoke check

Open a fresh demo session. Sign in, open a pet, select a region and season, inspect library guidance, ask about an appointment, and complete a simulated booking. Check PDF download, persistent demo state after reload and the admin sandbox separately. Confirm third-party runtime scripts and the favicon load.
