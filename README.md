
# HC/PG SA Daily Report

A simple Progressive Web Application (PWA) for recording
daily HC/PG SA store reports.

## Features

- Select reporting date.
- Select store from the predefined store list.
- Record Total Apps.
- Record Signed applications.
- Record Rejected applications.
- Record Cancelled applications.
- Select Non Apps (YES/NO).
- Prevent duplicate store entries for the same date.
- Add and delete report entries.
- Automatically save records using Local Storage.
- Restore saved reports when reopening the application.
- Export reports as PNG images.
- Installable as a Progressive Web App.
- Offline access through Service Worker caching.

## Project Structure

HC-PG-SA-Daily-Report/
│
├── index.html
├── manifest.json
├── sw.js
├── icon-192.png
├── icon-512.png
└── README.md

## Installation and Deployment

1. Upload all project files to a web hosting service.
2. Make sure the website uses HTTPS.
3. Open the website using Chrome or another supported browser.
4. Allow the Service Worker to register.
5. Use the browser menu and select Install App
   or Add to Home Screen.

## Offline Support

The Service Worker caches the main application files.

After the first successful online visit, the application
can reopen without an internet connection.

Note: The html2canvas library is loaded from jsDelivr.
PNG export requires that the library has been cached
or that an internet connection is available.

## Data Storage

Report entries are saved in the browser's Local Storage.

Data is stored locally on the device and is not
automatically synchronized between devices.

Clearing browser data may delete saved reports.

## Technologies Used

- HTML
- CSS
- JavaScript
- Local Storage API
- Service Worker API
- Web App Manifest
- html2canvas

## Application Name

HC/PG SA Daily Report

## Theme Color

#005bac
