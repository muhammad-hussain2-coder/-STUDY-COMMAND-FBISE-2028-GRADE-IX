# FBISE 2028 Study Command Centre

A self-contained HTML5 study-planning website for a Grade 9 FBISE Biology-group student. It is designed around the student's supplied routine, with an academic start at 10:30 AM, family responsibilities from 8:00–9:15 AM, breakfast when available, afternoon gym, and a Friday academic break after 12:00 PM.

## Features

- Responsive cinematic dashboard with a moonlit mountain wallpaper, dark glass panels and neon accent graphics
- Interactive monthly calendar for December 2026–March 2027, with study, test and Friday-break markers
- Circular weekly-progress visualisation linked to the progress checklist
- Search field with Ctrl+K shortcut and floating quick-navigation dock
- Responsive dashboard and sidebar navigation
- Daily routine and fixed weekly subject rotation
- Friday afternoon/evening protected as a break
- Book-selection notes and clear study instructions for all eight subjects
- Subject-specific weekly outputs and completion criteria
- December 2026–March 2027 preparation phases
- Ramadan-adjustable study plan
- Weekly progress tracker saved in the current browser using `localStorage`
- 70-minute focus timer
- Print-friendly timetable
- Direct links to official FBISE syllabus, scheme and assessment resources

## Run locally

1. Extract the ZIP file.
2. Keep the `assets` folder in the same location as `index.html`, then open `index.html` in Chrome, Edge or Firefox.
3. No installation, server, package manager or build step is required.

## Publish on GitHub Pages

1. Create a new GitHub repository (for example, `fbise-2028-study-hub`).
2. Upload `index.html`, `README.md`, and the complete `assets` folder (including `moonlit-study-wallpaper.webp`) to the repository root. Keep the `assets` folder next to `index.html`.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose the `main` branch and `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site. The published address will appear in the Pages settings.

## Important academic/edition note

This is a personal planning tool, not an official FBISE publication. The book notes distinguish core course textbooks from supplementary grammar resources. FBISE's 13 October 2026 teaching-material notice describes recommended material for academic year 2026–27 onwards and says the list is not conclusive. It does not establish that every core Grade 9 subject must use one universal NBF edition. Confirm exact 2027–28 textbook titles and editions with the institution/board notice applicable to the student's registration.

The Grade IX Surah list shown is taken from the FBISE Scheme of Studies document linked inside the site. Confirm that the same version applies to the actual examination session.

## Privacy

Progress checkboxes are saved locally in the browser on the device where the website is used. They are not uploaded to GitHub, synced to a server, or visible to anyone else unless the user changes the code to add such a service. Clearing browser site data can remove saved progress.
