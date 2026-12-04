# R & C Hay, Feed & Straw website

A mobile-friendly static website built with plain HTML, CSS and JavaScript. Brand palette: deep burgundy (#641E32), charcoal (#171719), antique gold (#C5A36A), and warm cream (#F5F0E8). It can be hosted free with GitHub Pages. Supabase is not required for this first version.

## Files
- `index.html` — page content and local-business SEO metadata
- `styles.css` — responsive styling
- `script.js` — mobile navigation and current footer year

## Preview on Android with Termux
1. Install Termux from a trusted source and open it.
2. Run:
   ```sh
   pkg update -y
   pkg install python -y
   ```
3. Put these three website files in one folder on your phone.
4. In Termux, `cd` into that folder and run:
   ```sh
   python -m http.server 8080
   ```
5. Open `http://127.0.0.1:8080` in your phone browser.

## Publish free with GitHub Pages
1. Create a new public GitHub repository, for example `rc-hay-feed-straw`.
2. Upload `index.html`, `styles.css`, and `script.js` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then Save.
6. GitHub will provide the public website URL after deployment.

## Before publishing — please verify
- Both phone numbers and the email address are correct and approved for public display.
- The street address is the correct customer-facing location.
- Delivery wording and service area are accurate.
- Product list and descriptions match what the business currently sells.
- The business approves the photos and overall design.

The photos in this starter use remote Unsplash image URLs. Replace them with photos of the actual hay, straw, deliveries, yard and team when available. The product cards intentionally do not show prices or promise live inventory.

## Optional next upgrade
Supabase can later store quote requests, customer inquiries or stock updates. Keep any Supabase secret/service-role key out of frontend files and public GitHub repositories.
