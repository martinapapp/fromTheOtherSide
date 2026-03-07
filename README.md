# From the Other Side

![Node.js](https://img.shields.io/badge/Node.js-22+-339933?logo=node.js&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-blue)

A community-driven web app for reporting, reading, and sharing paranormal sightings.
*[link here](https://fromtheotherside-production.up.railway.app/)*
*note: currently new sightings POSTed in production won't survive a redeploy*

## Index

- [About](#about)
- [Usage](#usage)
- [Development](#development)
- [Contribution](#contribution)
- [License](#license)

---

## About

A full-stack Node.js app that lets users submit and browse ghost sighting reports. The main goal was to learn how to:

- Build an HTTP server from scratch using Node's built-in `node:http` module (no Express)
- Serve static files with correct MIME types using `node:fs/promises` and `node:path`
- Handle RESTful API routes (`GET` and `POST`) with custom route handlers
- Parse and validate JSON request bodies manually
- Sanitize user input to prevent XSS using `sanitize-html`
- Use Server-Sent Events (SSE) to push live news updates to the client
- Emit and respond to custom events with Node's `EventEmitter`
- Persist data to a JSON file as a lightweight datastore
- Build an accessible, responsive front-end with semantic HTML and CSS Grid

---

## Usage

### Installation

1. Make sure you have **Node.js v22+** installed
2. Clone the repository:
   ```bash
   git clone https://github.com/your-username/from-the-other-side.git
   cd from-the-other-side
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the server:
   ```bash
   npm start
   ```
5. Open your browser and navigate to `http://localhost:8000`

### Commands

```bash
npm start        // Starts the production server on port 8000
npm run dev      // Starts the server with --watch for auto-restart on file changes
```

---

## Development

### Pre-Requisites

- A text editor (e.g. VS Code)
- Node.js v22 or higher
- A terminal / command line
- Basic knowledge of JavaScript and HTTP

### File Structure

| No | File Name | What it does |
|----|-----------|--------------|
| 1 | `server.js` | Entry point — creates the HTTP server and routes requests |
| 2 | `handlers/routeHandlers.js` | Handles GET, POST, and SSE `/api/news` routes |
| 3 | `utils/serveStatic.js` | Reads and serves static files from the `public/` directory |
| 4 | `utils/getData.js` | Reads and parses sightings from `data/data.json` |
| 5 | `utils/addNewSighting.js` | Appends a new sighting and writes back to `data/data.json` |
| 6 | `utils/parseJSONBody.js` | Reads the request stream and parses the JSON body |
| 7 | `utils/sanitizeInput.js` | Strips dangerous HTML from user input, allowing only `<b>` |
| 8 | `utils/sendResponse.js` | Helper to set status code, content type, and end the response |
| 9 | `utils/getContentType.js` | Maps file extensions to their MIME types |
| 10 | `events/sightingEvents.js` | EventEmitter that fires `sighting-added` after a POST |
| 11 | `utils/createAlert.js` | Listener that logs an alert to ghost hunters on new sightings |
| 12 | `data/data.json` | Flat-file database storing all sighting entries |
| 13 | `data/stories.js` | Array of news headlines streamed via SSE |
| 14 | `public/index.html` | Home page |
| 15 | `public/sightings.html` | Displays all sighting cards fetched from the API |
| 16 | `public/upload-sighting.html` | Form page for submitting a new sighting |
| 17 | `public/404.html` | Custom 404 page |
| 18 | `public/index.js` | Fetches sightings from `/api` and renders cards with expand/collapse |
| 19 | `public/upload-sighting.js` | Handles form submission, validation, and POST to `/api` |
| 20 | `public/index.css` | All site styles — layout, cards, form, responsive design |

### Build

The server is pure Node.js with no framework. On startup it listens on port 8000. Incoming requests are matched against URL patterns — `/api` for data, `/api/news` for the SSE stream, and everything else is served as a static file from `public/`. New sightings are written directly to `data/data.json` and an event fires to notify registered listeners (e.g. the alert system).

---

## Contribution

1. Found a bug? Open an issue and I'll try to fix it.
2. Advice? If you have ideas for improving the sighting submission flow or adding new paranormal features, let me know!

---

## License

Feel free to use this for your own practice!


**MIT** License.
