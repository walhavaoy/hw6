# Component Taxonomy and Priority Matrix

## Component Tree

```
hw6
  src/
    index.ts                    # Single-file Express application
  package.json                  # Project manifest
  tsconfig.json                 # TypeScript configuration
  Dockerfile                    # Container build (optional)
```

## Priority Matrix

| Priority | Component | Requirements | Phase |
|---|---|---|---|
| P0 - Critical | Project setup (package.json, tsconfig.json) | REQ-07 | Phase 1 |
| P0 - Critical | Express server + port 3000 | REQ-08 | Phase 2 |
| P0 - Critical | GET / HTML page (heading + time) | REQ-01 | Phase 2 |
| P0 - Critical | GET /api/greeting JSON endpoint | REQ-02 | Phase 2 |
| P0 - Critical | Button fetch + display greeting | REQ-03 | Phase 2 |
| P1 - Important | Dark theme + warm palette | REQ-04 | Phase 3 |
| P1 - Important | data-testid attributes | REQ-05 | Phase 3 |
| P1 - Important | Responsive layout | REQ-06 | Phase 3 |
| P2 - Nice to have | Dockerfile | REQ-09 | Phase 4 |

## Implementation Phases

1. **Phase 1: Project Setup** - Initialize npm project, TypeScript config, directory structure
2. **Phase 2: Core Server & Routes** - Express server with both endpoints and client-side fetch
3. **Phase 3: Styling & Polish** - Dark theme, responsive layout, data-testid attributes
4. **Phase 4: Dockerfile** - Optional containerized deployment
