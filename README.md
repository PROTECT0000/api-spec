Modular OpenAPI spec
====================

This folder contains the API spec split into smaller, readable files.

Entrypoint
- `index.yaml` — top-level OpenAPI document that references paths and components.

Structure
- `paths/` — one file per HTTP path (Path Item objects)
- `components/parameters.yaml` — reusable query/path params
- `components/responses.yaml` — reusable response objects
- `components/schemas/` — domain schemas split by area and aggregated via `index.yaml`

Bundling (optional)
- Tools like `redocly bundle` or `swagger-cli bundle` can generate a single file if needed:
  - redocly: `redocly bundle openapi/index.yaml -o openapi.json`
  - swagger-cli: `npx swagger-cli bundle openapi/index.yaml -o openapi.json`

Notes
- Security schemes are defined in `index.yaml` under `components.securitySchemes`.
- All `$ref` targets are relative to `index.yaml` and should work with common bundlers.

