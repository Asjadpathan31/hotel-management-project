# Hotel Management System

A browser-based hotel operations demo built with HTML, CSS and vanilla JavaScript. It includes a dashboard, room management, bookings, guest check-in/check-out and invoice previews.

## Run locally

Open `index.html` directly in a modern browser, or run a local static server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Features

- Dashboard with room, booking, occupancy and revenue summaries
- Add, edit and delete rooms (occupied rooms cannot be deleted)
- Create and cancel bookings with date and room-capacity validation
- Guest check-in and check-out workflow
- Additional booking charges and invoice preview
- Print invoice or use the browser's Save as PDF option
- Sample data can be loaded without overwriting existing rooms or booking history
- Data persists in the current browser through localStorage

## Free GitHub Pages deployment

A GitHub Actions workflow is included at `.github/workflows/deploy.yml`. To publish:
1. Open the repository's **Settings → Pages**.
2. Set the build and deployment source to **GitHub Actions**.
3. Push to `main` or run the workflow manually from the Actions tab.
4. The expected URL is `https://asjadpathan31.github.io/hotel-management-project/`.

The workflow checks JavaScript syntax and deploys the static files. A successful workflow is required before calling the site live.

## Important limitations

- This is a learning/demo application, not a production hotel system.
- Data is stored only in the current browser profile; it is not shared between users or devices.
- Clearing browser storage removes local demo records.
- Do not enter real guest personal data, payment card details or other sensitive information.
- The invoice's PDF action uses the browser print dialog; choose **Save as PDF** there.

## Files

- `index.html` — app structure
- `styles.css` — responsive styling
- `script.js` — room, booking, check-in, billing and localStorage logic

## Author

Asjad Pathan · [GitHub](https://github.com/Asjadpathan31) · [Portfolio](https://asjadpathan31.github.io/portfolio/)
