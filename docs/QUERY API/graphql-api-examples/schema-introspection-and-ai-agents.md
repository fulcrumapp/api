---
title: Schema Introspection and AI Agent Workflows
excerpt: Discover authorized forms, fields, filters, and linked-record relationships at runtime using membership-scoped introspection and compact SDL helpers for AI agents and MCP tools.
---

Because every Fulcrum organization defines its own apps, repeatables, and linked-record relationships, the GraphQL schema is synthesized dynamically per organization and scoped to the caller's membership. Standard GraphQL introspection (`__schema` and `__type`) lets developers, code generators, and AI agents discover the exact authorized graph at runtime.

Pure introspection queries execute **in memory** against the cached membership schema—with **zero hits to your organization database**.

## 1. Discover Available Root Queries (`__schema`)

Use a lightweight `__schema` query to list all authorized form and system root fields (including descriptions with each form's `resource_id`):

```graphql
query DiscoverRootFields {
  __schema {
    queryType {
      fields {
        name
        description
        type {
          kind
          name
          ofType {
            kind
            name
            ofType {
              kind
              name
              ofType {
                kind
                name
              }
            }
          }
        }
      }
    }
  }
}
```

Only apps the authenticated member is authorized to access appear in `queryType.fields`.

## 2. Inspect a Single App Type and Its Relationships (`__type`)

Once you know a root field's return type (for example `ParksRecord`), inspect its scalar columns, media helpers, repeatables, and authorized linked-record edges with `__type`:

```graphql
query InspectType($typeName: String!) {
  __type(name: $typeName) {
    name
    description
    fields {
      name
      description
      args {
        name
        type {
          kind
          name
          ofType {
            kind
            name
            ofType {
              kind
              name
              ofType {
                kind
                name
              }
            }
          }
        }
      }
      type {
        kind
        name
        ofType {
          kind
          name
          ofType {
            kind
            name
            ofType {
              kind
              name
            }
          }
        }
      }
    }
  }
}
```

```json
{
  "typeName": "ParksRecord"
}
```

Inspect `<TypeName>Filter` (for example `ParksRecordFilter`) to see every filterable column, operator input type, and relational filter field (`park_features`, `city_link`, etc.).

## 3. Compact SDL and Local Validation for AI Agents (`@fulcrumapp/fulcrum-js`)

Raw GraphQL introspection JSON can be verbose in an LLM context window. The upcoming `@fulcrumapp/fulcrum-js` GraphQL client includes built-in introspection helpers designed specifically for AI agents, MCP servers, and TypeScript tooling:

```typescript
import { FulcrumClient, FulcrumRegion } from '@fulcrumapp/fulcrum-js';
import { parse, validate } from 'graphql';

const client = new FulcrumClient({
  apiKey: process.env.FULCRUM_API_TOKEN!,
  region: FulcrumRegion.US,
  userAgent: 'MyAgent/1.0.0',
});

// 1. Compact GraphQL SDL (5-10x fewer tokens than raw introspection JSON)
const sdl = await client.graphql.introspectSDL();

// 2. Or build an executable client-side GraphQLSchema for local preflight validation
const schema = await client.graphql.introspectSchema();
const agentGeneratedQuery = `
  query {
    parks(limit: 10) {
      _record_id
      park_name
      city_link(limit: 3) {
        city_name
      }
    }
  }
`;

const errors = validate(schema, parse(agentGeneratedQuery));
if (errors.length === 0) {
  const result = await client.graphql.query(agentGeneratedQuery);
  console.log(result);
}
```

## Best Practices for AI Agents and MCP Integrations

1. **Discover once, cache per session**: Fetch `__schema` (or `introspectSDL()`) at the start of an agent workflow or cache it per user token rather than introspecting on every prompt.
2. **Inspect targeted types**: When an organization has many apps, first list root fields with `__schema { queryType { fields { name description } } }`, then call `__type(name: "...")` only for the specific form types relevant to the user's question.
3. **Use `Aggregate` fields for counting**: Prefer `<formName>Aggregate(where: ...) { count }` instead of fetching hundreds of rows to count them in the model context.
4. **Project minimal fields and small limits**: Select only the columns needed to answer the question and set explicit `limit` arguments (for example `limit: 10` on nested collections) to stay well within the complexity budget (`1,000`) and keep responses concise.
5. **Omit media `url` unless needed**: Skip `url` on `FulcrumFile` and system media types when you only need to know whether photos exist or inspect metadata.
6. **Respect membership scope**: Because unauthorized apps and linked-record targets are excluded from introspection automatically, an agent operating with a user's token can never discover or query apps outside that user's permissions.
