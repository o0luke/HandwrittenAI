# HandWrite v2

A client-side handwritten notes generator. The app is a single static HTML file and can be opened directly or hosted on Netlify or GitHub Pages.

## Features

- Handwriting fonts, custom font uploads, ink colors, paper styles, spacing, and realism controls
- Five realism presets and four starter text templates
- Multi-page preview with zoom and page navigation
- PNG and PDF export
- Locally saved text, settings, custom font, and signature
- Responsive settings drawer for phones

## Usage

Open `index.html` in a modern browser. Uploaded fonts and saved work stay in that browser's local storage; nothing is sent to a backend.

Keyboard shortcuts:

- `Ctrl + Enter`: export PDF
- `Alt + Left` / `Alt + Right`: previous / next preview page
- `Ctrl + Shift + R`: shuffle handwriting variations
- `Escape`: close the mobile settings drawer

The page uses Tailwind, Font Awesome, Google Fonts, and jsPDF CDNs, so those external resources require an internet connection.
