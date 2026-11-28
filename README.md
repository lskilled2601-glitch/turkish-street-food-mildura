# Turkish Street Food Mildura — website update

A responsive one-page website using plain HTML, CSS and JavaScript. No build step or framework is required.

## Files

- `index.html` — page structure, menu, review excerpts, embedded map and business information.
- `styles.css` — responsive red, black and white visual design.
- `script.js` — mobile navigation, current footer year and subtle reveal effects.
- `assets/turkish-street-food-logo.png` — the supplied square logo/profile image, used for the favicon and social preview metadata.

## Preview locally

Open `index.html` in a browser. For a local server, run `py -m http.server 8000` in this folder, then open `http://localhost:8000`.

## Publish to the existing GitHub / Cloudflare project

1. Extract the ZIP.
2. Upload and replace `index.html`, `styles.css`, `script.js`, and `README.md` in the repository root.
3. Upload the `assets` folder as well, keeping `assets/turkish-street-food-logo.png` at that exact path.
4. Commit the changes to the branch Cloudflare deploys (the current repository uses `main`).
5. Wait for Cloudflare to show a successful deployment, then hard-refresh the live website.

## Content and approval notes

- The hero/menu photos currently reference a restaurant food image displayed on the Uber Eats listing. Confirm the restaurant has permission to reuse this image on its own website; otherwise replace it with an owner-provided photo.
- Three short review excerpts are transcribed from public Google and DoorDash listing pages. Obtain the owner's approval before commercial use, and remove any excerpt the owner does not want displayed.
- Public delivery listings show Wednesday–Sunday, 12pm–8pm, with Monday and Tuesday closed. Confirm these hours directly with the owner, including public holiday arrangements.
- Local business listings show 481 Deakin Avenue, while the Uber Eats listing has also displayed 483 Deakin Avenue. Confirm the exact street number with the owner. The map embed searches for the business name rather than forcing a street-number pin.
- Menu item names and prices are based on publicly displayed Uber Eats and DoorDash menu information and can change. Confirm the live menu and prices with the restaurant before handover.
- Phone number currently shown: 0422 514 309.

No changes are pushed to GitHub or Cloudflare from this ZIP. Upload the files yourself to publish the replacement.
