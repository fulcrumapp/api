---
title: Query System Tables and Audit Access
excerpt: Inspect forms, projects, changesets, memberships, roles, schema metadata, and record links using GraphQL system root queries and aggregates.
---

All 20 Fulcrum Query API system tables are available as camelCase root fields on `Query`, each paired with a `<entity>Aggregate(where) { count }` field and enforced with strict membership row-level security.

## Forms, Projects, and Recent Changesets

```graphql
query OrgOverview {
  forms(orderBy: [{ name: ASC }], limit: 50) {
    form_id
    name
    status
    version
    projects_enabled
    updated_at
  }
  formsAggregate {
    count
  }

  projects(orderBy: [{ name: ASC }], limit: 50) {
    project_id
    name
    description
  }

  changesets(orderBy: [{ created_at: DESC_NULLS_LAST }], limit: 10) {
    changeset_id
    form_id
    created_at
    closed_at
    number_of_changes
    form {
      name
    }
  }
}
```

## Auditing Memberships and Roles

The `memberships` root field includes a built-in `role` relation edge to the `roles` table:

```graphql
query ActiveMembersWithRoles {
  memberships(
    where: { status: { _eq: "active" } }
    orderBy: [{ name: ASC_NULLS_LAST }]
    limit: 100
  ) {
    user_id
    name
    email
    status
    role {
      role_id
      name
      is_system
    }
  }
  membershipsAggregate(where: { status: { _eq: "active" } }) {
    count
  }
}
```

> 📘 Unconfirmed memberships
>
> For new memberships, `first_name`, `last_name`, and `name` are `null` until the member personally accesses the organization in the web app. API or mobile access alone does not confirm the membership.

## Inspecting Schema Metadata (`tables` and `columns`)

Just like in the SQL Query API, you can query `tables` and `columns` (scoped strictly to forms your membership can access):

```graphql
query AuthorizedTablesAndColumns($formId: String!) {
  tables(limit: 100) {
    name
    type
    parent
    form_id
  }
  columns(where: { form_id: { _eq: $formId } }, limit: 200) {
    table_name
    name
    type
    data_name
    field_type
  }
}
```

## Auditing Cross-Form Links (`recordLinks`)

The `recordLinks` system table enforces dual row-level security on both the source record and linked target record:

```graphql
query AuthorizedRecordLinks($formId: UUID!) {
  recordLinks(
    where: { form_id: { _eq: $formId } }
    limit: 50
  ) {
    record_link_id
    key
    form_id
    record_id
    linked_form_id
    linked_record_id
  }
  recordLinksAggregate(where: { form_id: { _eq: $formId } }) {
    count
  }
}
```
