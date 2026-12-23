# Al Raked Operations Dashboard

This is a responsive internal dashboard for Al Raked Car Wash. It turns service records from the main database into a clear view of daily activity, employee performance and business reporting.

## Main features

- Current and previous-day operational summaries
- Employee activity and monthly performance lookup
- Service, oil-change, add-on and company-account reports
- Vehicle history searches by licence plate
- Cached results for quicker return visits
- Responsive light and dark interfaces for desktop and mobile use

## System structure

The dashboard is a static HTML, CSS and JavaScript client. It requests prepared report data from the separate Google Apps Script backend and renders the results in the browser.

Serve the repository through a local static server or open the deployed dashboard. The configured public, read-only dashboard API is available without a sign-in screen. Its endpoint and access key are provided in `js/config.public.js` and are visible to website visitors.

Private service credentials must stay outside the repository and deployed static assets.

## Development note

AI-assisted coding supported parts of the interface implementation and debugging. I set the requirements, reviewed the behaviour and tested each report against the operational database.

## Repository scope

This repository contains the dashboard client only. The database, report generation and access controls are maintained separately.

The dashboard is publicly accessible. Its browser configuration is public, so the backend should expose only data approved for public access.
