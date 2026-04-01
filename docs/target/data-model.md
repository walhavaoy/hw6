# Data Model

## Overview

This application has no persistent data store. All data is ephemeral.

## Entities

### Greeting Response

Returned by `GET /api/greeting`.

```mermaid
erDiagram
    GREETING_RESPONSE {
        string greeting "Random greeting text"
    }
```

| Field | Type | Description |
|---|---|---|
| `greeting` | `string` | A randomly selected greeting message |

### Greetings Array (In-Memory)

Hardcoded constant in `src/index.ts`. An array of greeting strings from which one is randomly selected per API request.

**Example entries**:
- "Hello there!"
- "Howdy, partner!"
- "Greetings, traveler!"
- "Hey, how's it going?"
- "Welcome, friend!"

## Relationships

None. This is a stateless application with no database or external data dependencies.
