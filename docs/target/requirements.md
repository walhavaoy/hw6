# Requirements

## Functional Requirements

| ID | Priority | Description |
|---|---|---|
| REQ-01 | Must | GET `/` serves an HTML page with a "Hello World" heading and the current server time |
| REQ-02 | Must | GET `/api/greeting` returns a JSON response containing a random greeting |
| REQ-03 | Must | A button on the HTML page calls `/api/greeting` and displays the result on the page |

## Non-Functional Requirements

| ID | Priority | Description |
|---|---|---|
| REQ-04 | Must | Dark theme with warm color palette |
| REQ-05 | Must | All interactive/testable elements have `data-testid` attributes |
| REQ-06 | Must | Layout is mobile responsive |
| REQ-07 | Must | Single-file implementation in `src/index.ts` |
| REQ-08 | Must | Server listens on port 3000 |
| REQ-09 | Could | Dockerfile for containerized deployment |

## Assumptions
- Random greeting is selected server-side from a hardcoded list of greeting strings
- Server time is rendered at page load and does not auto-update
- No authentication or user roles needed (single public-facing page)
- No database or external integrations required
- No automated test suite required beyond `data-testid` attributes for future testing
- HTML, CSS, and client-side JS are served inline from the Express route (single-file constraint)
