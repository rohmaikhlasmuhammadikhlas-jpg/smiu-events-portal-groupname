# SMIU Events Portal

A responsive front-end university events portal built for the SE6A Web Engineering A group project.

## Technologies
- HTML5, CSS3, Bootstrap 5.3.3, Bootstrap Icons
- Vanilla JavaScript
- Git and GitHub

## Pages and features
- Home: hero, featured carousel, upcoming event cards, benefits, statistics
- Events: 10 event cards, live title search, category filter, schedule table
- Event Details: event information, accordion and registration modal
- Societies: 8 society cards and membership modal
- Registration: responsive form with client-side validation
- Contact: contact form, sample office information, map placeholder and team cards

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a browser, or use the VS Code Live Server extension.
3. Internet access is required for Bootstrap CDN and remote Unsplash images.

## Team members
Replace the placeholders below with your real group information:
| Member | Full name | Roll number | GitHub username | Responsibility |
|---|---|---|---|---|
| 1 | Add name | Add roll number | @username | Homepage and shared layout |
| 2 | Add name | Add roll number | @username | Events and event details |
| 3 | Add name | Add roll number | @username | Societies, forms and QA |

## Folder structure
```text
smiu-events-portal/
├── index.html
├── events.html
├── event-details.html
├── societies.html
├── register.html
├── contact.html
├── css/style.css
├── js/main.js
├── js/events.js
├── js/forms.js
├── images/events/
├── images/societies/
├── images/team/
└── README.md
```

## GitHub collaboration workflow
1. Create one repository named `smiu-events-portal-groupname`.
2. Add all group members and instructor `Hassan-Raza0` as collaborators.
3. Each member creates a feature branch; do not work directly on `main`.
4. Commit meaningful changes, push the branch, and open a pull request.
5. Each member reviews at least one teammate's pull request and responds to feedback.
6. Merge approved pull requests into `main`.

Example:
```bash
git checkout -b feature/events-page
git add .
git commit -m "Create responsive events page and filters"
git push -u origin feature/events-page
```

## Merge conflict documentation
Record the real conflict after your team resolves it:
- Cause: Describe the two concurrent edits made to `css/style.css`.
- Affected files: List the files shown by Git during the conflict.
- Resolution: Explain how both valid sets of CSS changes were retained and tested.
- Learning: Explain how smaller commits, communication and code review helped.

## Screenshots
Add genuine mobile and desktop screenshots after testing:
```md
![Homepage desktop](screenshots/home-desktop.png)
![Homepage mobile](screenshots/home-mobile.png)
```

## Important before submission
- Replace all three team-member placeholders with real names, roll numbers and GitHub usernames.
- Replace sample contact information with verified details or clearly keep it labelled as sample.
- Update event dates/venues with approved information.
- Capture your own screenshots and document the actual merge conflict.
- Verify all pages at 360px, 768px and 1200px widths.
