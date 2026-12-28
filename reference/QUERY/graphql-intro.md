---
title: GraphQL Query API (Labs)
excerpt: Fulcrum Labs preview — read-only GraphQL Query API endpoint overview, regional URLs, HTTP transport formats, authentication, and security parity with the SQL Query API.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---

> 🚧 Status: Fulcrum Labs
>
> The GraphQL Query API is a **Fulcrum Labs** feature—open to try for early feedback, not yet generally available (GA) or officially supported. Expect rough edges and potential breaking changes as we iterate, and test outside production workflows. The current v1 release is **read-only** (`query` operations only; mutations and subscriptions are rejected with `OPERATION_NOT_SUPPORTED`). Share feedback with our product team at [product@fulcrumapp.com](mailto:product@fulcrumapp.com).

The Fulcrum GraphQL Query API exposes a read-only, strongly typed GraphQL endpoint backed by a dynamically synthesized, membership-scoped schema for your organization. It lets you query form records, projects, changesets, repeatables, cross-form linked records, lazily signed media URLs, GeoJSON geometries, and all 20 system tables in a single request.

For conceptual guides, AI agent / MCP patterns, and worked examples, see the [GraphQL Query API Developer Guide](/docs/graphql-api-introduction) and [GraphQL API Examples](/docs/graphql-api-examples).

# Endpoints

The GraphQL API is mounted at `/query/graphql` on each regional API origin (**not** under `/api/v2`):

| Region | Endpoint URL |
| --- | --- |
| **United States (US)** | `https://api.fulcrumapp.com/query/graphql` |
| **Australia (AU)** | `https://api.fulcrumapp-au.com/query/graphql` |
| **Canada (CA)** | `https://api.fulcrumapp-ca.com/query/graphql` |
| **European Union (EU)** | `https://api.fulcrumapp-eu.com/query/graphql` |

## Supported HTTP Request Formats

| Method | Content-Type / Parameters | Description |
| --- | --- | --- |
| `POST /query/graphql` | `Content-Type: application/json` | JSON object `{ "query": "...", "variables": { ... }, "operationName": "..." }` (recommended). |
| `POST /query/graphql` | `Content-Type: application/graphql` | Raw UTF-8 GraphQL query document in the body. Optional `variables` (JSON-encoded object) and `operationName` may be passed as query parameters. |
| `GET /query/graphql` | `?query=...&variables=<json>&operationName=...` | URL-encoded query parameters. Useful for short queries and introspection. |

- Maximum request body size: **1 MB**.
- Only read-only `query` operations are permitted; `mutation` and `subscription` operations return `400 Bad Request` (`OPERATION_NOT_SUPPORTED`).

# Authentication & Security Parity

The GraphQL Query API shares the same authentication, subscription gating, rate limiting, and row/table-level security model as the SQL Query API, with stricter credential transport:

- **Header-only authentication**: Pass your API token in the `X-ApiToken` HTTP header (or use platform JWT authentication). OAuth support is planned for a future release.
- **Query-string `?token=` rejected**: Passing `?token=` in the URL always returns `401 Unauthorized` (`UNAUTHORIZED`) so tokens never leak into proxy or access logs.
- **Share tokens rejected**: View and report share tokens return `403 Forbidden` (`FORBIDDEN`).
- **Subscription gate**: Requires Query API access enabled on the organization subscription; otherwise returns `402 Payment Required` (`error.code: 1007`).
- **Maintenance mode**: Returns `503 Service Unavailable` when the organization or platform is offline for maintenance.
- **Membership-scoped schema**: Forms your membership cannot access never appear in GraphQL types, root fields, introspection (`__schema` / `__type`), linked-record edges, or filter inputs. Cached schemas (default 60s TTL) invalidate immediately when form access changes.
- **Row- and table-level security**:
  - Owners (`canManageRoles`) have read access across the organization database.
  - Non-owners are constrained to authorized forms, authorized projects, and (without record assignment permissions) records assigned to them or unassigned.
  - Cross-form linked records (`<data_name>`, `<data_name>_ids`, `<data_name>Aggregate`, relational `where` filters) and the `recordLinks` system table enforce **dual row-level security** on both source and target records.
  - System media tables (`photos`, `videos`, `audio`, `signatures`) enforce record-level access checks so media on unauthorized records is never returned, counted, or signed.
  - `columns` is scoped to authorized forms, `recordSeries` is scoped by form/project/assignment, and `devices`/`membershipsDevices` are scoped to the caller unless member-management permissions are granted.
- **Read-only execution**: Every data query compiles to a single parameterized PostgreSQL JSONB query executed inside a `BEGIN READ ONLY` transaction with `SET LOCAL statement_timeout` (10s default).

> ❗️ Header-only API tokens
>
> Never append `?token=...` to `/query/graphql`. Always send `X-ApiToken: <your-token>` as an HTTP header.

# Sample Request & Response

```sh
curl --request POST 'https://api.fulcrumapp.com/query/graphql' \
  --header 'Content-Type: application/json' \
  --header 'X-ApiToken: YOUR_API_TOKEN' \
  --data '{
    "query": "query { forms(orderBy: [{ name: ASC }], limit: 5) { form_id name status } formsAggregate { count } }"
  }'
```

```json
{
  "data": {
    "forms": [
      {
        "form_id": "19da1bbc-43e4-49b3-b70f-a63ec680268e",
        "name": "Parks",
        "status": "active"
      }
    ],
    "formsAggregate": {
      "count": 1
    }
  }
}
```

# Reference Sections

- [GraphQL Schema & Filtering](/reference/graphql-schema-and-filtering) — Identifier naming, all 20 system tables, scalars, media helpers, filter operators, and `OrderDirection`
- [GraphQL Limits & Errors](/reference/graphql-limits-and-errors) — Depth/complexity/pagination caps, rate limits, timeouts, HTTP status codes, and `extensions.code` reference
- [POST GraphQL Query](/reference/graphql-post) — Interactive `POST /query/graphql` endpoint explorer
- [GET GraphQL Query](/reference/graphql-get) — Interactive `GET /query/graphql` endpoint explorer
