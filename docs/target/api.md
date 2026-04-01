# API Contracts

## Endpoints

### GET /

Serves the main HTML page.

- **Response Content-Type**: `text/html`
- **Status**: `200 OK`
- **Body**: HTML document containing:
  - `<h1>` with "Hello World" text (`data-testid="heading"`)
  - Server time display (`data-testid="time-display"`)
  - Button to fetch greeting (`data-testid="greeting-button"`)
  - Greeting output area (`data-testid="greeting-output"`)
  - Inline CSS (dark theme, warm palette, responsive)
  - Inline JavaScript (fetch logic for greeting button)

### GET /api/greeting

Returns a random greeting as JSON.

- **Response Content-Type**: `application/json`
- **Status**: `200 OK`
- **Response Schema**:
  ```json
  {
    "greeting": "string"
  }
  ```
- **Example Response**:
  ```json
  {
    "greeting": "Howdy, partner!"
  }
  ```
- **Behavior**: Selects a random string from a hardcoded array of greetings on each request.
