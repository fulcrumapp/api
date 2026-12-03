---
title: OpenAPI and Postman Collection
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
The Fulcrum REST API's OpenAPI JSON is available on GitHub: [https://github.com/fulcrumapp/api/blob/v2/reference/rest-api.json](https://github.com/fulcrumapp/api/blob/v2/reference/rest-api.json)

You can use this file to import all REST API endpoints into HTTP request apps like [Postman](https://www.postman.com/).

## Import the Fulcrum REST API into Postman

1. Open Postman and go to your workspace.
2. Click **Use resources or import**, then select the **Import** tab.

   ![](https://raw.githubusercontent.com/fulcrumapp/api/refs/heads/v2/image/marker1-use-resources-or-import.png)

3. Open the GitHub link above and click **Raw** to view the raw JSON file. Copy the URL from your browser's address bar.

   ![](https://raw.githubusercontent.com/fulcrumapp/api/refs/heads/v2/image/marker-github-raw.png)

4. Paste the copied URL into the import text box.

   ![](https://raw.githubusercontent.com/fulcrumapp/api/refs/heads/v2/image/marker-paste-url.png)

5. Choose how you want to import the API. By default, Postman selects **OpenAPI 3.1 Specification with a Postman Collection**, which keeps the OpenAPI file and creates the collection. To import only the collection, select **Postman Collection**.

   ![](https://raw.githubusercontent.com/fulcrumapp/api/refs/heads/v2/image/marker3-import-choice.png)

6. Click **Import**. When the **Import Complete** message appears, check that the REST API collection shows in the left sidebar.

## Add your API token

1. Click the top level **REST API** collection.
2. Click the **Authorization** tab.
3. Replace the **Value** field with your own API token.

![](https://raw.githubusercontent.com/fulcrumapp/api/refs/heads/v2/image/marker4-authorization.png)

You are now ready to start sending requests!

![](https://raw.githubusercontent.com/fulcrumapp/api/refs/heads/v2/image/marker5-send-request.png)

For more details on importing, see Postman's guide: [Import data into Postman](https://learning.postman.com/docs/getting-started/importing-and-exporting/importing-data/).
