# Architecture

## System Design

This is a minimal single-process web application. One Express server handles both API and page-serving responsibilities.

```mermaid
graph TD
    Browser["Browser (Client)"]
    Express["Express Server<br/>src/index.ts<br/>Port 3000"]

    Browser -->|"GET /"| Express
    Express -->|"HTML + inline CSS/JS"| Browser
    Browser -->|"GET /api/greeting"| Express
    Express -->|"JSON { greeting }"| Browser
```

## Components

### Express Server (`src/index.ts`)
Single file containing:
- **HTML Route Handler** (`GET /`): Renders an HTML page with inline CSS and client-side JavaScript. Includes Hello World heading, current server time, and a greeting button.
- **API Route Handler** (`GET /api/greeting`): Returns a random greeting from a hardcoded array as JSON.
- **Server Bootstrap**: Creates Express app and listens on port 3000.

## Data Flow

1. User navigates to `http://localhost:3000/`
2. Server renders HTML with current server time embedded
3. User clicks "Get Greeting" button
4. Client-side JavaScript sends `fetch('/api/greeting')`
5. Server picks a random greeting from hardcoded array, returns `{ "greeting": "..." }`
6. Client-side JavaScript displays the greeting on the page

## Deployment (Optional)

If REQ-09 is implemented, a multi-stage Dockerfile:
- **Build stage**: Compiles TypeScript with `tsc`
- **Production stage**: Runs `node dist/index.js` with only production dependencies
