# Second Mate

A static Bootstrap 5 website concept for boat-owning recreational anglers who want to alternate hosting trips, share actual fishing expenses, and meet other owners.

## Get started
Open `index.html` in a browser, or run `python3 -m http.server 8000` within this folder and visit `http://localhost:8000`.

## Deploy to GitHub Pages
1. Create a new GitHub repository (for example, `second-mate`).
2. Upload the **contents of this folder**, including the assets folder, to the root of the repository.
3. In the repository, open **Settings → Pages**. Under Build and deployment, select Deploy from a branch, then the main branch and / (root).
4. Save and open the Pages URL once GitHub finishes publishing.

No build tools, framework installation, CDN access, backend or API keys needed. Bootstrap and Bootstrap Icons are bundled locally; all links are relative to work under a GitHub Pages repository path.

## Pages
- `index.html` — landing page, featured mates, search, and reciprocal hosting model.
- `people.html` — browse/filter/sort profiles, save favorites, and prioritize recommended matches by overlapping target species, area, and fishing style when your local profile exists.
- `profile.html?id=mike` — dynamic profile page (shared template populated from the URL).
- `calculator.html` — interactive cost-sharing estimator; optional profile ID prefills trip information.
- `my-profile.html` — create/edit a local boat-owner profile.

## Data & behavior
The six sample profiles in `assets/data.js` are entirely fictional, and the illustrative boat imagery is not an ownership verification. Profiles and favorites created by a visitor are stored only in that browser's localStorage. Introductions and trip estimates can be copied, but aren't sent and don't create bookings. This prototype intentionally has no real accounts, public submissions, ownership verification, payments, or shared messaging.

The cost formula is **(total boat fuel burn in gallons per hour × engine-running hours × price per gallon + bait + ice/supplies + launch/dock fees) ÷ number of anglers including the host**. Engine count and horsepower provide context; actual fuel burn must be entered, rather than inferred from horsepower alone. Fuel prices and sample expenses are illustrative, not real-time rates.

For a real community, add secure accounts, server-side data, verified ownership, moderation, privacy controls, and messaging. Review relevant boating and cost-sharing requirements with qualified local guidance before any real trips.

## Customize
- Edit `assets/data.js` to update the demo members, waters, boat details, target species, or sample cost assumptions.
- Edit `assets/styles.css` for colors, typography, card layout, and responsive design.
- Edit `assets/app.js` for filtering, rendering, cost calculations, favorite/profile storage and UI behavior.
- The bundled Bootstrap and Bootstrap Icons are MIT-licensed; see the headers and `assets/vendor-licenses.txt`.

Made as a GitHub Pages-ready front-end prototype.
