# Pride Diagnostics website

A responsive static website for Pride Diagnostics, Akola, built with HTML, CSS and vanilla JavaScript. No build tools or paid framework are required.

## Files
- `index.html` — page content, contact details, SEO metadata and map embed
- `styles.css` — responsive visual design
- `script.js` — mobile navigation and current year

## Preview locally
1. Download and extract the ZIP.
2. Open `index.html` in Chrome, Edge or Firefox.
3. For a more realistic local preview, use VS Code with the free Live Server extension.

## Publish free with GitHub Pages
1. Sign in to GitHub and create a **public** repository named `pride-diagnostics`.
2. Upload `index.html`, `styles.css`, `script.js` and this README to the repository root (not inside an extra nested folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for the deployment to finish. Your site will be available at:
   `https://YOUR-GITHUB-USERNAME.github.io/pride-diagnostics/`

## Connect a custom domain
1. Purchase a domain from a registrar of your choice (for example, a `.in` or `.com` domain). Check availability and renewal pricing before buying.
2. In the repository, open **Settings → Pages → Custom domain**.
3. Enter the exact domain you purchased and save.
4. At your domain registrar, add the DNS records recommended by GitHub Pages for your chosen domain type. For an apex/root domain, GitHub Pages commonly uses four A records:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
   For `www`, add a CNAME record pointing to `YOUR-GITHUB-USERNAME.github.io`.
   Follow GitHub's current custom-domain documentation and use the exact records it displays for your configuration.
5. Allow DNS time to propagate. Then enable **Enforce HTTPS** in Settings → Pages when the option becomes available.
6. Replace `https://YOUR-DOMAIN.in` in the JSON-LD block in `index.html` with your actual domain.

Official guide: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site

## Before going live — verify these details
- Confirm the exact laboratory name and address formatting.
- Confirm phone and WhatsApp numbers are correct.
- Add laboratory hours only after confirming them.
- Add the official logo and real laboratory photographs if available.
- Confirm which services and home collection areas are currently offered.
- Add only verified credentials/accreditations and genuine testimonials.
- Confirm the Google Maps pin opens the correct entrance/location.
- Review privacy and consent requirements before adding any patient-data form or report portal.

## Important
This is an informational website. The WhatsApp links open a chat; they do not create an appointment or collect a sample automatically. The map embed searches for Kamala Square / Durga Chowk in Akola and should be checked against the laboratory's exact pin before publication. The website does not claim NABL accreditation or promise turnaround times.
