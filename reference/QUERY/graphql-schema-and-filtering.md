---
title: GraphQL Schema & Filtering (Labs)
excerpt: Fulcrum Labs preview — dynamic identifier naming rules, all 20 system tables, custom scalars, unified repeatable and linked-record edges, filter operators, and sort directions.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---

Your GraphQL schema is generated dynamically from your organization's forms and scoped to the caller's membership. Use GraphQL introspection (`__schema` and `__type`) to inspect the exact types and fields available to your API token.

# Identifier Naming Rules

| Schema Element | Naming Convention | Example |
| --- | --- | --- |
| **Form root list field** | `camelCase` form name | `"Site Inspections"` → `siteInspections` |
| **Form root aggregate field** | `<rootField>Aggregate` | `siteInspectionsAggregate` |
| **Form record type** | `PascalCase` form name + `Record` | `"Site Inspections"` → `SiteInspectionsRecord` |
| **Repeatable item type** | `PascalCase` `<form>_<data_name>` + `Item` | `"Parks"` + `park_features` → `ParksParkFeaturesItem` |
| **Filter input type** | `<TypeName>Filter` | `SiteInspectionsRecordFilter`, `ProjectFilter` |
| **OrderBy input type** | `<TypeName>OrderBy` | `SiteInspectionsRecordOrderBy`, `ProjectOrderBy` |
| **Column field names** | Non-alphanumeric characters replaced with `_`; single leading `_` preserved (e.g., `_record_id`, `_geometry`). Reserved `__` prefixes become `f__...`; leading digits become `f_...`. | `_record_id`, `park_name`, `f_2026_score` |
| **Collision disambiguation** | Duplicate root fields, type names, or columns receive numeric suffixes (`_2`, `_3`, ...). If a repeatable `data_name` collides with an existing field, `<data_name>_items` is used; if a record link `data_name` collides, `<data_name>_records` is used. | `notes`, `notes_2`, `items_items`, `parent_records` |

# Root Queries

## Form Collections

Every authorized form exposes two root fields on `Query`:

```graphql
<camelCaseFormName>(
  where: <FormType>Filter
  orderBy: [<FormType>OrderBy!]
  limit: Int
  offset: Int
): [<FormType>!]!

<camelCaseFormName>Aggregate(
  where: <FormType>Filter
): AggregateResult!
```

`AggregateResult` has a single non-null field: `count: Int!`.

## System Tables (20 Entities)

Every Fulcrum system table is exposed as a root collection field paired with `<rootField>Aggregate(where) { count }`:

| Root Field | Aggregate Field | GraphQL Type | Underlying Table | Built-in Edges & Special Fields |
| --- | --- | --- | --- | --- |
| `projects` | `projectsAggregate` | `Project` | `projects` | Scoped to membership project permissions |
| `forms` | `formsAggregate` | `Form` | `forms` | Scoped to authorized forms |
| `changesets` | `changesetsAggregate` | `Changeset` | `changesets` | `form: Form` edge |
| `photos` | `photosAggregate` | `Photo` | `photos` | `url: String` (lazy signed), `form: Form` edge; record-level RLS |
| `videos` | `videosAggregate` | `Video` | `videos` | `url: String` (lazy signed); record-level RLS |
| `audio` | `audioAggregate` | `Audio` | `audio` | `url: String` (lazy signed); record-level RLS |
| `signatures` | `signaturesAggregate` | `Signature` | `signatures` | `url: String` (lazy signed); record-level RLS |
| `choiceLists` | `choiceListsAggregate` | `ChoiceList` | `choice_lists` | Organization choice lists |
| `classificationSets` | `classificationSetsAggregate` | `ClassificationSet` | `classification_sets` | Organization classification sets |
| `roles` | `rolesAggregate` | `Role` | `roles` | Organization roles |
| `memberships` | `membershipsAggregate` | `Membership` | `memberships` | `role: Role` edge |
| `membershipsForms` | `membershipsFormsAggregate` | `MembershipForm` | `memberships_forms` | Membership-to-form assignments |
| `membershipsProjects` | `membershipsProjectsAggregate` | `MembershipProject` | `memberships_projects` | Membership-to-project assignments |
| `membershipsLayers` | `membershipsLayersAggregate` | `MembershipLayer` | `memberships_layers` | Membership-to-layer assignments |
| `membershipsDevices` | `membershipsDevicesAggregate` | `MembershipDevice` | `memberships_devices` | Scoped to caller unless `canManageMembers` |
| `devices` | `devicesAggregate` | `Device` | `devices` | Scoped to caller unless `canManageMembers` |
| `tables` | `tablesAggregate` | `TableMeta` | `tables` | Scoped to authorized forms |
| `columns` | `columnsAggregate` | `ColumnMeta` | `columns` | Scoped to authorized forms |
| `recordLinks` | `recordLinksAggregate` | `RecordLink` | `record_links` | Dual-RLS on source & linked records |
| `recordSeries` | `recordSeriesAggregate` | `RecordSeries` | `record_series` | Scoped by form, project, and assignment |

# Custom Scalars & Built-in Object Types

| Type | Kind | Description |
| --- | --- | --- |
| `DateTime` | Scalar | ISO-8601 date/time string (for example `"2026-06-15T14:30:00.000Z"`). |
| `UUID` | Scalar | UUID identifier string. |
| `JSON` | Scalar | Arbitrary JSON value (for example `_gps_device_capture`, `exif`, `elements`). |
| `GeoJSON` | Scalar | PostGIS geometry serialized as a GeoJSON object (`ST_AsGeoJSON`). Accepts GeoJSON objects or JSON strings in spatial filter inputs. |
| `FulcrumFile` | Object | Structured media object `{ id: String, type: String, version: String, url: String }`. `url` is lazily signed **only when selected**. |
| `AggregateResult` | Object | `{ count: Int! }` aggregate count over a filtered collection. |

# Record & Repeatable Relationship Edges

Form record types and repeatable item types expose consistent relationship fields:

- **`project: Project`**: Present when projects are enabled on the form (joins `_project_id` on records or `_record_project_id` on repeatables, security-filtered).
- **`changeset: Changeset`**: Joins `_changeset_id` to `changesets` (security-filtered).
- **Structured media helpers**:
  - Multi-file fields (`PhotoField`, `VideoField`, `AudioField`, `AttachmentField`) expose `<data_name>_files: [FulcrumFile]`.
  - Single-file fields (`SignatureField`) expose `<data_name>_file: FulcrumFile`.
- **Repeatables** (`<data_name>`):
  - `<data_name>(where, orderBy, limit, offset): [<RepeatableType>!]!`
  - `<data_name>Aggregate(where): AggregateResult!`
  - Relational `where` filter `<data_name>: <RepeatableType>Filter`
- **Authorized Record Links** (`<data_name>`):
  - `<data_name>(where, orderBy, limit, offset): [<TargetFormType>!]!`
  - `<data_name>_ids: [UUID!]!` (RLS-filtered linked record UUIDs)
  - `<data_name>Aggregate(where): AggregateResult!`
  - Relational `where` filter `<data_name>: <TargetFormType>Filter`
  - If the caller is not authorized to access the linked target form, the link field, `_ids`, `Aggregate`, and relational filter are **omitted completely** from the schema.

# Filter Operators (`where`)

## Logical Combinators

Every `<Type>Filter` input supports:

| Operator | Type | Description |
| --- | --- | --- |
| `_and` | `[<Type>Filter!]` | All nested filter predicates must match. |
| `_or` | `[<Type>Filter!]` | At least one nested filter predicate must match. |
| `_not` | `<Type>Filter` | Negates the nested filter predicate. |

Multiple fields specified at the same level of a `<Type>Filter` object are combined with logical `AND`.

## Scalar Filter Inputs

| Filter Input | Supported Operators |
| --- | --- |
| `StringFilter` | `_eq`, `_neq`, `_in`, `_nin`, `_like`, `_ilike`, `_nlike`, `_nilike`, `_gt`, `_gte`, `_lt`, `_lte`, `_isNull` |
| `IntFilter` | `_eq`, `_neq`, `_in`, `_nin`, `_gt`, `_gte`, `_lt`, `_lte`, `_isNull` |
| `FloatFilter` | `_eq`, `_neq`, `_in`, `_nin`, `_gt`, `_gte`, `_lt`, `_lte`, `_isNull` |
| `DateTimeFilter` | `_eq`, `_neq`, `_in`, `_nin`, `_gt`, `_gte`, `_lt`, `_lte`, `_isNull` |
| `UUIDFilter` | `_eq`, `_neq`, `_in`, `_nin`, `_isNull` |
| `BooleanFilter` | `_eq`, `_neq`, `_isNull` |
| `JSONFilter` | `_eq`, `_neq`, `_contains` (PostgreSQL `@>`), `_isNull` |

## Array Filter Inputs

| Filter Input | Supported Operators |
| --- | --- |
| `StringArrayFilter` | `_contains` (`@>`), `_containedBy` (`<@`), `_overlaps` (`&&`), `_isNull` |
| `IntArrayFilter` | `_contains` (`@>`), `_containedBy` (`<@`), `_overlaps` (`&&`), `_isNull` |
| `FloatArrayFilter` | `_contains` (`@>`), `_containedBy` (`<@`), `_overlaps` (`&&`), `_isNull` |

## Spatial Filter Input (`GeometryFilter`)

| Operator | Input Type | Description |
| --- | --- | --- |
| `_intersects` | `GeoJSON` | `ST_Intersects` against the supplied GeoJSON geometry (SRID 4326). |
| `_within` | `GeoJSON` | `ST_Within` against the supplied GeoJSON geometry (SRID 4326). |
| `_contains` | `GeoJSON` | `ST_Contains` against the supplied GeoJSON geometry (SRID 4326). |
| `_dwithin` | `DWithinInput` (`{ geometry: GeoJSON!, distance: Float! }`) | `ST_DWithin` on geography; `distance` is in **meters**. |
| `_bbox` | `BBoxInput` (`{ minLon: Float!, minLat: Float!, maxLon: Float!, maxLat: Float! }`) | Bounding box intersection in WGS84 (`EPSG:4326`). |
| `_isNull` | `Boolean` | Matches rows where the geometry column `IS NULL` (`true`) or `IS NOT NULL` (`false`). |

## Relational `where` Filters (`EXISTS`)

Both repeatables and authorized record links appear as nested filter fields on the parent's `<Type>Filter` input. Each compiles to an RLS-enforced SQL `EXISTS (...)` subquery:

- Passing `{ <data_name>: { field: { _eq: "value" } } }` matches parent rows with at least one authorized child or linked record satisfying the nested filter.
- Passing an empty filter object `{ <data_name>: {} }` matches parent rows with at least one authorized child or linked record.
- Relational filter nesting is bounded to a maximum depth of **2** hops (`RELATIONAL_FILTER_DEPTH_EXCEEDED`).

# Ordering (`orderBy`)

Pass an array of `<Type>OrderBy` objects to sort results by one or more scalar columns (`string`, `int`, `float`, `boolean`, `datetime`, `uuid`). Each field accepts an `OrderDirection` enum value:

| `OrderDirection` Value | SQL Equivalent |
| --- | --- |
| `ASC` | `ASC` |
| `DESC` | `DESC` |
| `ASC_NULLS_FIRST` | `ASC NULLS FIRST` |
| `ASC_NULLS_LAST` | `ASC NULLS LAST` |
| `DESC_NULLS_FIRST` | `DESC NULLS FIRST` |
| `DESC_NULLS_LAST` | `DESC NULLS LAST` |
