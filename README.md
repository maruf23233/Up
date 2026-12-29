# YouTube-style two-step landing page

A responsive, single-file landing page inspired by the supplied screenshot.

## Run locally
1. Unzip the project.
2. Open `index.html` in a modern browser.
3. Paste a direct public X post URL, for example `https://x.com/username/status/123456789`.
4. Continue, review the URL, open the post, and save the demo submission.

## Publish on deed.page
1. Open your deed.page project/editor.
2. Create or open the website project where you want this page.
3. Replace the page's existing HTML/code with the full contents of `index.html` (or upload `index.html` if the editor supports file upload).
4. Save the project and use the platform's Publish/Deploy action.
5. Open the published URL in a private/incognito browser and test the Paste and Continue flow.
6. If you want a custom subdomain, open the project's domain/settings area and set the available subdomain there. Availability and exact menu labels depend on deed.page.

## Important implementation notes
- This is a front-end demo. It validates the shape of a public X post URL; it does not contact X or verify engagement.
- "Save submission" stores the record in the visitor's own browser using localStorage. It does not send submissions to you.
- For real visitor submissions, connect a backend/database or a trusted form endpoint, add spam protection, and publish a privacy notice. Never collect X passwords or ask visitors to log in through this page.
- The page is not affiliated with or endorsed by YouTube or X. Use their names/logos only if you have permission.
