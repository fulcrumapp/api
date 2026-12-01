---
title: Query Media Fields and Lazy Signed URLs
excerpt: Fetch structured FulcrumFile objects and lazily signed download URLs on form media fields and system media tables without paying URL-signing overhead when you only need metadata.
---

Fulcrum media fields (photos, videos, audio, attachments, and signatures) are exposed in two ways in GraphQL:

1. **On form and repeatable types**: Structured media helper fields return `FulcrumFile` objects (`<data_name>_files` for multi-file fields such as photos, videos, audio, and attachments; `<data_name>_file` for single-file signature fields).
2. **On system media root fields**: `photos`, `videos`, `audio`, and `signatures` expose full media metadata tables plus a `url` field.

> 📘 Lazy URL signing
>
> Download URLs (`FulcrumFile.url`, `Photo.url`, `Video.url`, `Audio.url`, `Signature.url`) are **only signed when the `url` field is included in your selection set**. Omit `url` when you only need media IDs, EXIF metadata, or counts to keep responses fast and compact.

## Querying Media on Form Records

```graphql
query ParksWithPhotos {
  parks(limit: 10, orderBy: [{ _updated_at: DESC_NULLS_LAST }]) {
    _record_id
    park_name
    # Multi-file field (PhotoField, VideoField, AudioField, AttachmentField)
    entrance_photos_files {
      id
      type
      version
      url
    }
    # Single-file field (SignatureField)
    inspector_signature_file {
      id
      type
      url
    }
  }
}
```

### Sample Response

```json
{
  "data": {
    "parks": [
      {
        "_record_id": "2c8a3c12-1b94-4d0b-a4fa-82f2d27f3190",
        "park_name": "Zilker Metropolitan Park",
        "entrance_photos_files": [
          {
            "id": "059c6e25-1327-437f-801f-b4a8f320df5e",
            "type": "photo",
            "version": null,
            "url": "https://api.fulcrumapp.com/..."
          }
        ],
        "inspector_signature_file": {
          "id": "7b944f0d-e81e-4b3a-a32c-2b5f7df633d1",
          "type": "signature",
          "url": "https://api.fulcrumapp.com/..."
        }
      }
    ]
  }
}
```

## Querying System Media Tables (`photos`, `videos`, `audio`, `signatures`)

Use the system media root queries when you need EXIF metadata, dimensions, capture coordinates, or cross-form media audits. All four system media tables enforce record-level security—media belonging to records you cannot access is excluded from rows, counts, and URL signing.

```graphql
query RecentUploadedPhotos($formId: UUID!) {
  photos(
    where: {
      _and: [
        { form_id: { _eq: $formId } }
        { uploaded_at: { _isNull: false } }
      ]
    }
    orderBy: [{ created_at: DESC_NULLS_LAST }]
    limit: 25
  ) {
    photo_id
    record_id
    file_size
    content_type
    latitude
    longitude
    uploaded_at
    exif
    url
    form {
      form_id
      name
    }
  }
  photosAggregate(
    where: {
      _and: [
        { form_id: { _eq: $formId } }
        { uploaded_at: { _isNull: false } }
      ]
    }
  ) {
    count
  }
}
```

## Performance Tip: Metadata-Only Queries

When auditing EXIF data, checking upload status, or feeding media inventories to an AI agent, omit `url` until a specific file needs to be downloaded:

```graphql
query PhotoMetadataOnly($recordId: UUID!) {
  photos(where: { record_id: { _eq: $recordId } }, limit: 50) {
    photo_id
    file_size
    content_type
    created_at
    exif
  }
}
```
