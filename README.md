# CivicFlow

CivicFlow is a dark-themed smart-city civic-complaint demonstration interface. It presents a workflow for reporting and tracking civic issues and for administrative/field-officer review.

> **Project status:** This repository contains the frontend demo extracted from the supplied HTML file. The supplied file does not include a separate backend server, API, or database. Browser-local demo storage and simulated integrations must not be mistaken for a production backend.

## Repository structure

```text
CivicFlow/
├── index.html
├── assets/
│   ├── app.js
│   └── styles.css
├── backend/
│   └── README.md
├── docs/
│   └── implementation-notes.md
└── README.md
```

## Technology

- HTML5
- CSS
- JavaScript (bundled React application)

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. If your browser restricts local module loading, run a local static server from the repository root:

   ```bash
   python -m http.server 8000
   ```

4. Open `http://localhost:8000` in your browser.

No backend server is required for the current frontend demo.

## Demo data and storage

The frontend uses browser `localStorage` for demo application data and `sessionStorage` for demo login-session state. Data is local to the browser and is not shared between users or devices.

The source includes demo login values:
- Admin: `admin123`
- Field Officer: `field123`

These are demonstration credentials embedded in the frontend, not secure authentication. Do not use them for a real deployment.

## Backend

A separate backend was not present in the supplied HTML source. See [`backend/README.md`](backend/README.md) for the current status and suggested future server-side components.

## Limitations

- Demo/sample data only.
- No server-side authentication or authorization.
- No shared database or server API found in the supplied source.
- SMS and LoRa-related functionality is simulated; live provider/gateway integration is not included in this source.

## Future enhancements

- Add a secure backend API and database.
- Implement server-side authentication and role permissions.
- Connect real SMS and IoT/LoRa infrastructure.
- Add production-grade validation, logging, monitoring, and deployment configuration.

## License

No license has been specified for this project.
