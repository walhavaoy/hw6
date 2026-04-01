# HW6 - Hello World Web Application

## Overview
A minimal Hello World web application using Node.js, Express, and TypeScript. Serves an HTML page with a greeting heading, server time, and a button to fetch random greetings from an API endpoint. Styled with a dark theme and warm color palette.

## Tech Stack
- **Runtime**: Node.js
- **Framework**: Express 4.x
- **Language**: TypeScript 5.x
- **Build**: tsc (TypeScript compiler)
- **Dev runner**: ts-node

## Directory Structure
```
hw6/
  src/
    index.ts          # Single-file Express server (all routes, HTML, CSS inline)
  dist/               # Compiled JS output (gitignored)
  docs/
    target/           # Requirements and design specs
    implemented/      # Implementation coverage tracking
  package.json
  tsconfig.json
```

## Build / Run / Test Commands
```bash
npm install           # Install dependencies
npm run build         # Compile TypeScript (tsc)
npm run start         # Run compiled server (node dist/index.js)
npm run dev           # Run in dev mode (ts-node src/index.ts)
```

## Code Conventions
- **Single-file constraint**: All server code, routes, HTML, CSS, and client-side JS live in `src/index.ts`
- **TypeScript strict mode**: No `any` types; define interfaces for all data shapes
- **Port**: Server listens on port 3000
- **No external CSS/JS**: All styling and client scripts are inline in the HTML response
- **data-testid attributes**: All interactive/testable elements must have `data-testid` attributes
- **Prefix unused params**: Use underscore prefix for unused function parameters (e.g., `_req`, `_res`)

## Key Design Decisions
- HTML, CSS, and client-side JavaScript are served inline from Express route handlers to satisfy the single-file requirement
- Random greetings are selected server-side from a hardcoded array
- Server time is rendered at page load (no auto-update)
- No database, authentication, or external integrations
- Dark background with warm accent colors (use CSS custom properties)
- Mobile-responsive layout using viewport meta tag and fluid CSS

## Requirements Reference
See `docs/target/requirements.md` for full requirement IDs (REQ-01 through REQ-09).
