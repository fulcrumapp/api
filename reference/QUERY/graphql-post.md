---
title: POST GraphQL Query (Labs)
excerpt: Fulcrum Labs preview — execute a read-only GraphQL query via HTTP POST using JSON or raw application/graphql payloads.
api:
  file: graphql-api.json
  operationId: graphql-post
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---

# Request Examples

```sh cURL (JSON)
curl --request POST 'https://api.fulcrumapp.com/query/graphql' \
  --header 'Content-Type: application/json' \
  --header 'X-ApiToken: YOUR_API_TOKEN' \
  --data '{
    "query": "query RecentParks($limit: Int!) { parks(orderBy: [{ _updated_at: DESC_NULLS_LAST }], limit: $limit) { _record_id park_name project { name } park_features(limit: 5) { feature_name } city_link(limit: 5) { _record_id city_name } } parksAggregate { count } }",
    "variables": { "limit": 10 },
    "operationName": "RecentParks"
  }'
```

```sh cURL (application/graphql)
curl --request POST 'https://api.fulcrumapp.com/query/graphql' \
  --header 'Content-Type: application/graphql' \
  --header 'X-ApiToken: YOUR_API_TOKEN' \
  --data-raw 'query { forms(orderBy: [{ name: ASC }], limit: 20) { form_id name status } }'
```

```typescript JavaScript / TypeScript (@fulcrumapp/fulcrum-js)
import { FulcrumClient, FulcrumRegion, gql } from '@fulcrumapp/fulcrum-js';

const client = new FulcrumClient({
  apiKey: process.env.FULCRUM_API_TOKEN!,
  // Choose US, AU, CA, or EU; client.graphql automatically targets <region-origin>/query/graphql
  region: FulcrumRegion.US,
  userAgent: 'MyApp/1.0.0',
});

const QUERY = gql`
  query RecentParks($limit: Int!) {
    parks(orderBy: [{ _updated_at: DESC_NULLS_LAST }], limit: $limit) {
      _record_id
      park_name
      project {
        name
      }
      city_link(limit: 5) {
        _record_id
        city_name
      }
    }
    parksAggregate {
      count
    }
  }
`;

// Available in the upcoming GraphQL update to @fulcrumapp/fulcrum-js
const data = await client.graphql.query(QUERY, { limit: 10 });
console.log(data);
```

```python Python
import os
import requests

response = requests.post(
    "https://api.fulcrumapp.com/query/graphql",
    headers={
        "Content-Type": "application/json",
        "X-ApiToken": os.environ["FULCRUM_API_TOKEN"],
    },
    json={
        "query": """
            query RecentForms($limit: Int!) {
              forms(orderBy: [{ name: ASC }], limit: $limit) {
                form_id
                name
                status
              }
              formsAggregate {
                count
              }
            }
        """,
        "variables": {"limit": 10},
        "operationName": "RecentForms",
    },
    timeout=15,
)
response.raise_for_status()
print(response.json())
```
