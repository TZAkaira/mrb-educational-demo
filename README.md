# MRB — Mass Report Bot · System Simulation (plain web build)

A frontend-only simulation. Every target, job, report and chart is fictional and generated
locally in your browser. **No real reports are submitted and no external platform is contacted.**

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app: HTML, CSS, JavaScript and fonts in one file. No npm, no build step, no internet needed. |
| `favicon.svg` | Browser tab icon. |
| `.htaccess` | Optional, for Hostinger: forces HTTPS and sets cache/security headers. |

## Run it locally
Double-click `index.html`. It opens in your browser and works offline.

## Put it on Hostinger
1. hPanel → Websites → Manage → **File Manager** → open `public_html/`.
2. Upload `index.html`, `favicon.svg` and `.htaccess` (enable "show hidden files" to see `.htaccess`).
3. Open your domain. Works the same in a sub-folder (e.g. `public_html/mrb-system/`) with no changes.

Pages use addresses like `yourdomain.com/#/dashboard`, so refreshing any page always works.

## System login
`system@mrb.local` / `system1234`, or click **Enter System Mode**.

## Pages
Landing · Login · Dashboard · Targets · Report Simulation (5-step wizard + live view) · Results (export report) ·
Jobs · Activity Logs · Analytics · Settings · Profile · Architecture · Presentation Mode.

## Language
Use the **العربية / English** button in the bottom corner to switch the whole interface between English and Arabic (right-to-left). The choice is saved in the browser.

Data and settings are saved in your browser (localStorage). Reset them in **Settings → System configuration → Reset data**.

## Editing the source
The readable source code (React + TypeScript) is in `mrb-educational-demo-source.zip`. After editing, run
`npm install` then `npm run build:web` and copy `dist-web/index.html` here.

*Mass Report Bot — System Simulation · Built as a simulation system · Simulation Mode • No real reports submitted*
