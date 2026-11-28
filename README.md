# CCxC Foundation Demo
A simple, responsive, front-end website and local operating dashboard for Creative Culture × Capital (CCxC).

## Files
- `index.html`: public-facing editorial site
- `dashboard.html`: records dashboard
- `styles.css`: responsive visual system
- `site.js`: homepage records rendering
- `dashboard.js`: local dashboard logic

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a browser.
3. Open `dashboard.html` separately to add/edit/delete documentation records and event pipeline items.
4. Records are saved in the browser's localStorage on that device/browser only.
5. Export a JSON backup periodically.

## Important demo limitations
This is not a secure, multi-user CMS. It has no login, server-side database, upload pipeline or access control. Data is local to a browser and may be lost if browser storage is cleared. Don't enter confidential or personal data. A production version should add server-side authentication, a database, controlled media storage, backups, input validation, privacy policy and monitoring.

## Free publishing: GitHub Pages
1. Create a GitHub account or sign in.
2. Create a new repository. Name it `ccxc-demo` (or similar). Choose Public for the free GitHub Pages route.
3. Upload all files in this folder to the repository root. Ensure `index.html` is in the root, not nested inside another folder.
4. In the repository, open **Settings** → **Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Choose branch `main` and folder `/ (root)`, then Save.
7. Wait a few minutes. GitHub Pages will display the website URL in Settings → Pages.
8. Share the URL. The dashboard is at `/dashboard.html`.

## Alternate fast demo
Use Netlify Drop: sign in to Netlify, then drag the extracted folder onto its manual deploy/drop area. The UI may change; confirm the deployed URL in your account.

## Using the dashboard
- Open `dashboard.html`.
- Add documentation records or event/relationship pipeline items.
- Use Edit or Delete on existing rows.
- Export JSON to back up all records.
- Export CSV for the event tracker.
- The homepage displays records marked `Published`.

## Production roadmap
1. Move records from browser storage to database.
2. Add secure login and role permissions.
3. Add image upload and media optimisation.
4. Add editorial workflow (draft, review, published).
5. Add search, tags, linked organisations and related records.
6. Add privacy, cookie and contact policies.
7. Add analytics and error monitoring.
8. Add backups and tested restore process.
9. Add automated tests and deployment checks.
