# UI Specification

## Page Inventory

Single page served at `GET /`.

## Component Hierarchy

```
<html>
  <head>
    <meta viewport>         -- Responsive viewport
    <style>                 -- Inline CSS (dark theme, warm palette)
  <body>
    <main>
      <h1>                  -- "Hello World" heading [data-testid="heading"]
      <p>                   -- Server time display [data-testid="time-display"]
      <button>              -- "Get Greeting" button [data-testid="greeting-button"]
      <p>                   -- Greeting output area [data-testid="greeting-output"]
    <script>                -- Inline client-side JavaScript
```

## Interaction Flows

### Page Load
1. Server generates HTML with current timestamp
2. Browser renders dark-themed page with heading, time, button

### Fetch Greeting
1. User clicks "Get Greeting" button
2. Client JS calls `fetch('/api/greeting')`
3. Response JSON is parsed
4. `greeting` value is displayed in the greeting output element

## Styling

### Theme
- **Background**: Dark color (e.g., `#1a1a2e` or similar)
- **Text**: Light/warm color for readability
- **Accents**: Warm palette (amber, orange, coral tones)
- **Implementation**: CSS custom properties for all colors

### Responsive Layout
- Viewport meta tag: `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- Fluid layout using relative units (rem, %, vw)
- Mobile-friendly tap targets (min 44px)
- Centered content with max-width constraint

## data-testid Attributes

| Element | data-testid |
|---|---|
| Main heading | `heading` |
| Server time display | `time-display` |
| Greeting button | `greeting-button` |
| Greeting output | `greeting-output` |
