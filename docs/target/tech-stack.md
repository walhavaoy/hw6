# Tech Stack

## Runtime
- **Node.js**: >= 18.x LTS

## Framework
- **Express**: ^4.21.0 - HTTP server and routing

## Language
- **TypeScript**: ^5.3.3 - Type-safe JavaScript

## Dependencies

### Production
| Package | Version | Purpose |
|---|---|---|
| express | ^4.21.0 | HTTP server framework |

### Development
| Package | Version | Purpose |
|---|---|---|
| @types/express | ^4.17.21 | TypeScript type definitions for Express |
| @types/node | ^20.11.0 | TypeScript type definitions for Node.js |
| ts-node | ^10.9.2 | TypeScript execution engine for development |
| typescript | ^5.3.3 | TypeScript compiler |

## Build Toolchain
- **tsc**: TypeScript compiler - compiles `src/` to `dist/`
- **ts-node**: Direct TypeScript execution for development

## Optional
- **Docker**: Multi-stage build for containerized deployment (REQ-09)
