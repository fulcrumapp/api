---
title: Query Repeatables and Linked Records Together
excerpt: Traverse parent records, nested repeatables, cross-form linked records, projects, changesets, and nested aggregates in a single GraphQL request.
---

One of the primary advantages of the Fulcrum GraphQL Query API is that **repeatables and cross-form linked records share the exact same query syntax**. You do not need to pack related entities into a single giant repeatable just to avoid multi-call REST stitching or complex SQL joins.

For any repeatable or authorized Record Link field with data name `<data_name>`, the parent record (or parent repeatable) exposes:

- `<data_name>(where, orderBy, limit, offset)` — the typed list of child or linked records
- `<data_name>Aggregate(where) { count }` — row-level-security-filtered count
- `<data_name>_ids` *(record links only)* — row-level-security-filtered list of linked record UUIDs
- Relational `where` filtering via `<data_name>: { ... }` (compiled to an RLS-enforced `EXISTS` check)

## Query

This example queries a **Parks** app (`parks`) that has:
- a repeatable section `park_features` (with a nested repeatable `maintenance_logs`)
- a Record Link field `city_link` pointing to a separate **Cities** app
- project and changeset associations

```graphql
query ParksWithRepeatablesAndLinks($citySearch: String!) {
  parks(
    where: {
      _and: [
        { city_link: { city_name: { _ilike: $citySearch } } }
        { park_features: { condition: { _eq: "needs_repair" } } }
      ]
    }
    orderBy: [{ park_name: ASC_NULLS_LAST }]
    limit: 20
  ) {
    _record_id
    park_name
    _status
    project {
      project_id
      name
    }
    changeset {
      changeset_id
      closed_at
    }
    # Repeatable section (with nested repeatable)
    park_features(
      where: { condition: { _eq: "needs_repair" } }
      orderBy: [{ feature_name: ASC }]
      limit: 10
    ) {
      _child_record_id
      feature_name
      condition
      maintenance_logs(limit: 5) {
        _child_record_id
        logged_date
        notes
      }
    }
    park_featuresAggregate(where: { condition: { _eq: "needs_repair" } }) {
      count
    }
    # Cross-form linked records — identical traversal syntax
    city_link(limit: 5) {
      _record_id
      city_name
      state
    }
    city_link_ids
    city_linkAggregate {
      count
    }
  }
  parksAggregate(
    where: {
      _and: [
        { city_link: { city_name: { _ilike: $citySearch } } }
        { park_features: { condition: { _eq: "needs_repair" } } }
      ]
    }
  ) {
    count
  }
}
```

### Variables

```json
{
  "citySearch": "%Austin%"
}
```

## How It Works

1. **Single SQL execution**: The GraphQL engine compiles the entire selection—including repeatables, nested repeatables, linked records, aggregates, and `project`/`changeset` edges—into one parameterized PostgreSQL JSONB query.
2. **Relational `EXISTS` filters**: Passing `{ city_link: { city_name: { _ilike: "%Austin%" } } }` matches only parks linked to at least one authorized Cities record whose `city_name` matches `"%Austin%"`. Passing an empty object (`{ park_features: {} }`) matches parent records that have at least one authorized child or linked record.
3. **Dual row-level security**: If the caller does not have permission to access the target **Cities** app, `city_link`, `city_link_ids`, `city_linkAggregate`, and the `city_link` filter field are omitted from the schema completely. If the caller has app access but is project- or assignment-scoped, only authorized target records appear in `city_link`, `city_link_ids`, and `city_linkAggregate`.
4. **Repeatable-owned record links**: Record Link fields placed inside a repeatable section work the same way and correlate on both the repeatable item (`_child_record_id`) and its parent record (`_record_id`).

## Common Variations

**Match records that have any linked record (non-empty existence check):**

```graphql
query ParksWithAnyCity {
  parks(where: { city_link: {} }, limit: 25) {
    _record_id
    park_name
    city_link_ids
  }
}
```

**Find records with no matching repeatable items using `_not`:**

```graphql
query ParksWithoutDefects {
  parks(where: { _not: { park_features: { condition: { _eq: "needs_repair" } } } }, limit: 25) {
    _record_id
    park_name
  }
}
```

**Keep complexity low on deep graphs:** Always specify tight `limit` values on nested repeatables and record links (default nested limit is `25`, max `100`). Nested list limits multiply into the static query complexity score.
