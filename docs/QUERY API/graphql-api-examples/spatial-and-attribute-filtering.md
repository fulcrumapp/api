---
title: Spatial Filtering, Attribute Filters, Ordering, and Pagination
excerpt: Combine logical filters, text and array operators, PostGIS spatial predicates (_bbox, _dwithin, _intersects, _within), multi-column sorting, and offset pagination.
---

Every form, repeatable, and system table collection supports typed `where`, `orderBy`, `limit`, and `offset` arguments. PostGIS geometry columns (such as `_geometry`) serialize directly as `GeoJSON` objects and support spatial predicates via `GeometryFilter`.

## Spatial + Attribute Filter Query

This query finds open inspections inside a WGS84 bounding box (`_bbox`) and within 500 meters of a reference point (`_dwithin`), matching a case-insensitive pattern and array tag overlap, with deterministic sorting and total-count pagination:

```graphql
query FilteredInspections(
  $bbox: BBoxInput!
  $origin: GeoJSON!
  $tags: [String!]!
  $limit: Int!
  $offset: Int!
) {
  siteInspections(
    where: {
      _and: [
        { _status: { _in: ["open", "in_review"] } }
        { site_name: { _ilike: "%substation%" } }
        { hazard_tags: { _overlaps: $tags } }
        { _geometry: { _bbox: $bbox } }
        { _geometry: { _dwithin: { geometry: $origin, distance: 500 } } }
        { _updated_at: { _gte: "2026-01-01T00:00:00Z" } }
      ]
    }
    orderBy: [
      { priority_score: DESC_NULLS_LAST }
      { _updated_at: DESC_NULLS_LAST }
    ]
    limit: $limit
    offset: $offset
  ) {
    _record_id
    _status
    site_name
    priority_score
    hazard_tags
    _latitude
    _longitude
    _geometry
    _updated_at
  }
  siteInspectionsAggregate(
    where: {
      _and: [
        { _status: { _in: ["open", "in_review"] } }
        { site_name: { _ilike: "%substation%" } }
        { hazard_tags: { _overlaps: $tags } }
        { _geometry: { _bbox: $bbox } }
        { _geometry: { _dwithin: { geometry: $origin, distance: 500 } } }
        { _updated_at: { _gte: "2026-01-01T00:00:00Z" } }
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
  "bbox": {
    "minLon": -97.80,
    "minLat": 30.20,
    "maxLon": -97.68,
    "maxLat": 30.32
  },
  "origin": {
    "type": "Point",
    "coordinates": [-97.7431, 30.2672]
  },
  "tags": ["electrical", "high_voltage"],
  "limit": 50,
  "offset": 0
}
```

## Spatial Predicates Reference

| Operator | Input Type | Behavior |
| --- | --- | --- |
| `_bbox` | `BBoxInput` (`minLon`, `minLat`, `maxLon`, `maxLat`) | Intersects a WGS84 (`EPSG:4326`) bounding envelope |
| `_dwithin` | `DWithinInput` (`geometry: GeoJSON!`, `distance: Float!`) | Within `distance` **meters** using PostGIS geography `ST_DWithin` |
| `_intersects` | `GeoJSON` | Matches geometries intersecting the supplied GeoJSON geometry |
| `_within` | `GeoJSON` | Matches geometries completely within the supplied GeoJSON polygon |
| `_contains` | `GeoJSON` | Matches geometries containing the supplied GeoJSON geometry |
| `_isNull` | `Boolean` | Matches records with (`false`) or without (`true`) a geometry value |

### Polygon Containment Example (`_within`)

```graphql
query RecordsInZone($zone: GeoJSON!) {
  siteInspections(
    where: { _geometry: { _within: $zone } }
    limit: 100
  ) {
    _record_id
    site_name
    _geometry
  }
}
```

```json
{
  "zone": {
    "type": "Polygon",
    "coordinates": [
      [
        [-97.76, 30.25],
        [-97.72, 30.25],
        [-97.72, 30.29],
        [-97.76, 30.29],
        [-97.76, 30.25]
      ]
    ]
  }
}
```

## Filtering JSON Columns (`_gps_device_capture`)

JSON/JSONB columns expose `JSONFilter` (`_eq`, `_neq`, `_contains`, `_isNull`). Use `_contains` for PostgreSQL JSONB containment (`@>`):

```graphql
query RtkCaptures {
  siteInspections(
    where: { _gps_device_capture: { _contains: { fix_type: "RTK" } } }
    limit: 50
  ) {
    _record_id
    site_name
    _gps_device_capture
  }
}
```

## Pagination Tips

- Root collections default to `limit: 50` and accept up to `limit: 500`.
- Nested collections (repeatables and record links) default to `limit: 25` and accept up to `limit: 100`.
- `offset` is capped at `100,000`. Always include an explicit `orderBy` with a unique tie-breaker (such as `_record_id: ASC`) for stable paging.
- Pair a root collection with `<formName>Aggregate(where: ...)` in the same request to retrieve total matching counts without a second HTTP call.
