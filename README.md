# JAI NAGAR website

## Build and deploy

This archive is intentionally packaged with `package.json` at the ZIP root. Do not set a nested project directory when deploying this archive.

- Node.js: 20.19+ (Node 22 recommended)
- Install: `npm ci`
- Build: `npm run build`
- Output directory: `dist`

For Vercel, set **Root Directory** to `./` (the repository root), **Build Command** to `npm run build`, and **Output Directory** to `dist`.

## Pages

- `/` — cinematic entrance and original scroll animation
- `/master-plan` — rotatable 3D-style 63-plot layout and plot selection
- `/project-details` — project overview, gallery, location and enquiries

The 3D layout is a visual reconstruction from the supplied plan. Verify all plot geometry and legal particulars against the approved survey/layout documents before using it for a sale. Plot prices and availability are enquiry-only.


## Netlify deployment settings

- Base directory: leave blank (project root)
- Build command: `npm run build`
- Publish directory: `dist`
- Node version: `22.16.0` (also specified in `.nvmrc` and `netlify.toml`)
