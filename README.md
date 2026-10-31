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

To configure a local copy:

1. Copy `js/config.example.js` to `js/config.js`.
2. Add the Apps Script endpoint and access key.
3. Serve the repository through a local static server.

`js/config.js` is ignored by Git so deployment values are not committed.

## Development note

AI-assisted coding supported parts of the interface implementation and debugging. I set the requirements, reviewed the behaviour and tested each report against the operational database.

## Repository scope

This repository contains the dashboard client only. The database, report generation and access controls are maintained separately.

A browser configuration value can be inspected by anyone who can load the page, so it should not be treated as strong authentication. A production deployment should enforce authorization in the backend and limit the data returned to each approved user.
