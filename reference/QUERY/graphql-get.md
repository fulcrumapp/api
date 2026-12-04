---
title: GET GraphQL Query (Labs)
excerpt: Fulcrum Labs preview — execute a read-only GraphQL query via HTTP GET with URL query parameters and X-ApiToken header authentication.
api:
  file: graphql-api.json
  operationId: graphql-get
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---

> ❗️ Header authentication required
>
> Even when using `GET /query/graphql`, pass your API token in the `X-ApiToken` header. Requests containing `?token=` in the query string are rejected with `401 Unauthorized`.

# Request Example

```sh cURL
curl --get 'https://api.fulcrumapp.com/query/graphql' \
  --header 'X-ApiToken: YOUR_API_TOKEN' \
  --data-urlencode 'query=query ListForms($limit: Int!) { forms(orderBy: [{ name: ASC }], limit: $limit) { form_id name status } }' \
  --data-urlencode 'variables={"limit":10}' \
  --data-urlencode 'operationName=ListForms'
```
