---
title: GraphQL Query API (Labs)
excerpt: Fulcrum Labs preview — query records, projects, repeatables, linked records, media, and system metadata in a single typed GraphQL request with membership-scoped schema introspection.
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

## What is the GraphQL Query API?

The Fulcrum GraphQL Query API provides read-only, strongly typed access to your organization's forms, records, repeatables, linked records, media, and system metadata through a single `/query/graphql` endpoint. Your schema is synthesized dynamically per organization and scoped strictly to your membership's permissions, sharing the same authentication, rate limits, subscription gating, and row- and table-level security as the SQL Query API.

For complete endpoint details, schema/filter specifications, and error codes, see the [GraphQL Query API reference](/reference/graphql-intro).

## Why GraphQL?

### Linked records as easy as repeatables

In traditional REST or SQL integrations, traversing normalized data across separate apps often requires stitching together multiple API calls or writing multi-table SQL joins across link tables. As a result, teams sometimes pack related entities into oversized repeatable sections just to keep queries simple.

With GraphQL, **linked records and repeatables use the exact same syntax**:

- Traverse child repeatables (`park_features`) and cross-form linked records (`city_link`) in a single request
- Filter parents by child or linked-record attributes using relational `where` filters (`EXISTS`)
- Retrieve row-level-security-filtered linked IDs (`<data_name>_ids`) and nested counts (`<data_name>Aggregate { count }`) without extra round-trips

Normalized data modeling across linked apps becomes as effortless to query as nested repeatables.

### Built for AI agents and MCP tools

AI agents and Model Context Protocol (MCP) tools work best when they can inspect an exact schema before constructing a query:

- **Membership-scoped runtime introspection (`__schema` / `__type`)**: Agents discover only the apps, fields, repeatables, and linked-record relationships the caller is authorized to read—and introspection executes in memory without hitting your organization database.
- **Exact field projections**: Request only the fields needed for a task, minimizing response size and LLM token overhead.
- **Strong typing and static validation**: Invalid field names, wrong filter types, or unsupported operations fail fast with structured GraphQL errors before touching the database.

### Report generation and modern integrations

Every GraphQL query compiles into a single parameterized PostgreSQL JSONB query—avoiding N+1 database round-trips—making it well-suited for report templates, dashboards, and external integrations that combine records, projects, media, and linked entities.

### GraphQL vs. SQL Query API

| Capability | GraphQL Query API (`/query/graphql`) | SQL Query API (`/api/v2/query`) |
| --- | --- | --- |
| **Traversal across repeatables & linked records** | Declarative nested selections in one request | Manual SQL `JOIN`s across form, repeatable, and link tables |
| **Schema discovery** | Typed runtime introspection (`__schema`, `__type`) | Query `tables` and `columns` system tables |
| **Output formats** | JSON (with native `GeoJSON` objects and lazy signed media URLs) | JSON, CSV, GeoJSON, Postgres SQL |
| **Ad-hoc SQL analytics (CTEs, window functions, custom PostGIS)** | Filtered collections, ordering, spatial predicates, and counts | Full read-only PostgreSQL & PostGIS SQL |
| **Security & subscription parity** | Shared `query_api_enabled` gate, rate limits, and RLS | Shared `query_api_enabled` gate, rate limits, and RLS |

## Regional Endpoints

Unlike REST endpoints under `/api/v2`, the GraphQL endpoint is mounted at `/query/graphql` on your region's API origin:

| Region | GraphQL Endpoint |
| --- | --- |
| **United States (US)** | `https://api.fulcrumapp.com/query/graphql` |
| **Australia (AU)** | `https://api.fulcrumapp-au.com/query/graphql` |
| **Canada (CA)** | `https://api.fulcrumapp-ca.com/query/graphql` |
| **European Union (EU)** | `https://api.fulcrumapp-eu.com/query/graphql` |

### Supported HTTP Requests

- **`POST /query/graphql` (`Content-Type: application/json`)**: JSON body with `{ "query": "...", "variables": { ... }, "operationName": "..." }` (recommended).
- **`POST /query/graphql` (`Content-Type: application/graphql`)**: Raw GraphQL query string in the request body; optional `variables` (JSON-encoded object) and `operationName` may be passed as query parameters.
- **`GET /query/graphql`**: Query parameters `?query=...&variables=<json>&operationName=...`.

Maximum request payload size is **1 MB**. Only read-only `query` operations are supported in this Labs release; `mutation` and `subscription` operations are rejected with `400 Bad Request` (`OPERATION_NOT_SUPPORTED`). Read-write mutations are planned separately.

## Authentication, Permissions, and Security

The GraphQL API enforces strict security parity with the SQL Query API:

- **Header-only credentials**: Authenticate with `X-ApiToken: <your-api-token>` (or a platform JWT). OAuth support is planned for a future release.
- **No query-string tokens**: Requests passing `?token=` in the URL are rejected with `401 Unauthorized` to prevent credentials from leaking into access logs.
- **No share tokens**: View and report share tokens are rejected with `403 Forbidden`.
- **Subscription & availability gates**: Requires an organization subscription with Query API access enabled (otherwise `402 Payment Required`, code `1007`). During offline maintenance windows, requests return `503 Service Unavailable`.
- **Rate limits**: Subject to the same per-user/organization Query API rate limits (default 5,000 requests per 10-minute window), returning `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset` headers and `429 Too Many Requests` with `Retry-After` when exceeded.
- **Membership-scoped dynamic schema**: Unauthorized apps never appear in GraphQL types, root query fields, introspection (`__schema` / `__type`), linked-record edges, or filter inputs. Schemas are cached briefly (60 seconds default) and invalidated immediately when form access permissions change.
- **Row- and table-level security**:
  - Organization owners have read access across their organization database.
  - Non-owners are restricted to authorized forms, authorized projects, and (without record assignment permissions) records assigned to them or unassigned.
  - Cross-form record links and the `recordLinks` system table enforce **dual row-level security** on both the source and target records.
  - System media tables (`photos`, `videos`, `audio`, `signatures`) enforce record-level access checks so media belonging to hidden records is never returned, counted, or signed.
  - Queries run inside a read-only database transaction (`BEGIN READ ONLY`) with a 10-second statement timeout.

> ❗️ Keep API tokens in headers only
>
> Never pass your API token in a URL query string. The GraphQL endpoint explicitly rejects `?token=` requests with `401 Unauthorized`.

## Quick Start

### Using cURL

```sh
curl --request POST 'https://api.fulcrumapp.com/query/graphql' \
  --header 'Content-Type: application/json' \
  --header 'X-ApiToken: YOUR_API_TOKEN' \
  --data '{
    "query": "query RecentParks($status: String!) { parks(where: { _status: { _eq: $status } }, orderBy: [{ _updated_at: DESC_NULLS_LAST }], limit: 10) { _record_id _status park_name project { project_id name } park_features(limit: 5) { _child_record_id feature_name } city_link(limit: 5) { _record_id city_name } } }",
    "variables": { "status": "open" }
  }'
```

### Using `@fulcrumapp/fulcrum-js`

> 📘 SDK availability
>
> The `client.graphql` helper (`query`, `raw`, `introspect`, `introspectSchema`, `introspectSDL`, and `gql`) is included in the upcoming GraphQL update to `@fulcrumapp/fulcrum-js`.

```typescript
import { FulcrumClient, FulcrumRegion, gql } from '@fulcrumapp/fulcrum-js';

const client = new FulcrumClient({
  apiKey: process.env.FULCRUM_API_TOKEN!,
  region: FulcrumRegion.US,
  userAgent: 'MyApp/1.0.0',
});

const PARKS_QUERY = gql`
  query RecentParks($status: String!) {
    parks(
      where: { _status: { _eq: $status } }
      orderBy: [{ _updated_at: DESC_NULLS_LAST }]
      limit: 10
    ) {
      _record_id
      park_name
      project {
        name
      }
      park_features(limit: 5) {
        _child_record_id
        feature_name
      }
      city_link(limit: 5) {
        _record_id
        city_name
      }
    }
  }
`;

// Execute a GraphQL query (automatically targets https://api.fulcrumapp.com/query/graphql)
const data = await client.graphql.query(PARKS_QUERY, { status: 'open' });

// Fetch compact SDL for AI agents, MCP tools, or codegen
const sdl = await client.graphql.introspectSDL();
```

## Next Steps

- Explore practical queries in [GraphQL API Examples](/docs/graphql-api-examples)
- Review identifier naming, system tables, scalars, and filter operators in [GraphQL Schema & Filtering](/reference/graphql-schema-and-filtering)
- Check depth, complexity, pagination, and error codes in [GraphQL Limits & Errors](/reference/graphql-limits-and-errors)
- Try requests directly in [POST GraphQL Query](/reference/graphql-post) and [GET GraphQL Query](/reference/graphql-get)
