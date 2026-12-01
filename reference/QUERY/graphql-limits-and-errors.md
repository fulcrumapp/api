---
title: GraphQL Limits & Errors (Labs)
excerpt: Fulcrum Labs preview — rate limits, query depth/alias/complexity budgets, pagination caps, statement timeouts, HTTP status codes, and GraphQL error codes.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---

To protect organization databases from runaway queries and accidental N+1 fan-out, every GraphQL request is statically validated against structural limits before SQL compilation and executed under strict read-only timeouts.

# Server Limits & Timeouts

| Limit | Default | Notes |
| --- | --- | --- |
| **Request payload size** | `1 MB` | Applies to both `application/json` and `application/graphql` POST bodies. |
| **Statement timeout** | `10 seconds` | Enforced via `SET LOCAL statement_timeout` inside `BEGIN READ ONLY`. |
| **Rate limit** | `5,000` req / 10 min | Per user and organization (configurable per account). Shared with SQL Query API. |
| **Schema cache TTL** | `60 seconds` | Invalidated immediately when form access permissions change. |
| **Max selection depth** | `8` (`16` for introspection) | Exceeding returns `DEPTH_LIMIT_EXCEEDED`. |
| **Max root fields** | `10` | Maximum root selections per operation (`ROOT_FIELD_LIMIT_EXCEEDED`). |
| **Max aliases** | `25` | Maximum aliased fields per operation (`ALIAS_LIMIT_EXCEEDED`). Prototype-polluting aliases (`__proto__`, `constructor`, `prototype`) are forbidden (`BAD_USER_INPUT`). |
| **Max static complexity** | `1,000` (`75,000` for introspection) | List limits multiply child field complexity; nested aggregates (`10`), `_ids` (`5`), filter leaves (`1`), and relational `EXISTS` hops (`25`) also contribute (`COMPLEXITY_LIMIT_EXCEEDED`). |
| **Root collection `limit`** | Default `50`, Max `500` | Must be between `0` and `500` (`LIMIT_OUT_OF_RANGE`). |
| **Nested collection `limit`** | Default `25`, Max `100` | Applies to repeatables and record links (`LIMIT_OUT_OF_RANGE`). |
| **Max `offset`** | `100,000` | Applies to root and nested collections (`OFFSET_OUT_OF_RANGE`). |
| **Max filter tree depth** | `12` | Maximum nesting of `where` logical/field objects (`FILTER_DEPTH_LIMIT_EXCEEDED`). |
| **Max relational filter depth** | `2` | Maximum nested relational `EXISTS` filter hops (`RELATIONAL_FILTER_DEPTH_EXCEEDED`). |
| **Max filter operator leaves** | `500` | Maximum scalar operator predicates per operation (`COMPLEXITY_LIMIT_EXCEEDED`). |
| **Max SQL parameters** | `32,767` | Maximum compiled positional parameters per operation (`COMPLEXITY_LIMIT_EXCEEDED`). |

# Rate Limit Headers

Every rate-limited response includes standard headers:

| Header | Description |
| --- | --- |
| `X-RateLimit-Limit` | Maximum requests permitted in the current window. |
| `X-RateLimit-Remaining` | Remaining requests available in the current window. |
| `X-RateLimit-Reset` | Unix timestamp (seconds) when the current window resets. |
| `Retry-After` | Present on `429 Too Many Requests` responses; seconds to wait before retrying. |

# HTTP Status Codes

| Status Code | Meaning |
| --- | --- |
| `200 OK` | Request parsed, validated, and executed. Includes successful responses (`{ "data": ... }`) and SQL execution-time errors such as query timeouts (`{ "data": null, "errors": [...] }`). |
| `400 Bad Request` | Missing/invalid HTTP parameters, GraphQL syntax error, schema validation error, mutation/subscription rejection, or exceeded depth/alias/limit/complexity guard. |
| `401 Unauthorized` | Missing/invalid API token, or forbidden `?token=` query-string credential. |
| `402 Payment Required` | Organization subscription does not have Query API enabled (`code: 1007`), trial expired (`1003`), or account suspended (`1006`). |
| `403 Forbidden` | Share token (view/report share) attempted on `/query/graphql`. |
| `429 Too Many Requests` | Rate limit exceeded. Respect the `Retry-After` header before retrying. |
| `503 Service Unavailable` | Organization or platform is in offline maintenance mode. |

# GraphQL Error Codes (`extensions.code`)

GraphQL errors follow the standard envelope `{ "errors": [{ "message": "...", "locations": [...], "extensions": { "code": "..." } }] }`:

| `extensions.code` | HTTP Status | Cause & Resolution |
| --- | --- | --- |
| `UNAUTHORIZED` | `401` | Missing/invalid credentials or `?token=` query parameter used. Send `X-ApiToken` as a header. |
| `FORBIDDEN` | `403` | Share token used on GraphQL route. Use an organization API token instead. |
| `BAD_USER_INPUT` | `400` | Invalid request parameters (`query`, `variables`, `operationName`), invalid filter operator value, or forbidden alias (`__proto__`, `constructor`, `prototype`). |
| `GRAPHQL_VALIDATION_FAILED` | `400` | Missing or unknown `operationName`, or empty document without an operation. (Standard GraphQL syntax and schema validation errors also return HTTP `400` with `message` and `locations`.) |
| `OPERATION_NOT_SUPPORTED` | `400` | `mutation` or `subscription` operation submitted. Only read-only `query` operations are supported. |
| `DEPTH_LIMIT_EXCEEDED` | `400` | Selection nesting exceeded `8` levels (`16` for introspection). Flatten selections or split into separate queries. |
| `ROOT_FIELD_LIMIT_EXCEEDED` | `400` | More than `10` root fields selected in one operation. Split into multiple requests. |
| `ALIAS_LIMIT_EXCEEDED` | `400` | More than `25` field aliases used in one operation. |
| `LIMIT_OUT_OF_RANGE` | `400` | `limit` is negative or exceeds `500` (root) or `100` (nested). |
| `OFFSET_OUT_OF_RANGE` | `400` | `offset` is negative or exceeds `100,000`. Narrow your `where` filter instead of deep offset paging. |
| `FILTER_DEPTH_LIMIT_EXCEEDED` | `400` | `where` filter tree nesting exceeded `12` levels. Simplify nested `_and`/`_or`/`_not` groups. |
| `RELATIONAL_FILTER_DEPTH_EXCEEDED` | `400` | Nested relational `EXISTS` filter exceeded `2` hops. |
| `COMPLEXITY_LIMIT_EXCEEDED` | `400` | Query exceeded static complexity (`1,000`), filter leaf (`500`), or parameter (`32,767`) budget. Pass smaller `limit` values on root and nested collections and select fewer fields. |
| `QueryTimeoutError` | `200` | Compiled SQL exceeded the 10-second `statement_timeout`. Add selective `where` filters (for example `_status`, `_updated_at`, or `_bbox`) and reduce nested collection `limit`s. |
| `QueryBadDataError` | `200` | Database rejected a malformed filter value (for example invalid UUID, timestamp, or GeoJSON). |
| `QueryFailedError` | `200` | Internal query execution error (message is masked to `"A query execution error occurred."`). |
