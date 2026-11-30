# Overview

JSONPlaceholder is a free REST API that provides simulated resources for testing, prototyping, and application development. Developers can interact with predefined datasets without configuring a backend service or database.

This guide walks you through submitting your first API request, interpreting the response, and verifying that the request was successful.

## Prerequisites

Before proceeding, ensure that you have the following:

- An active internet connection.
- An API client, such as Postman [(installation here)](https://www.postman.com/downloads/){:target="_blank" rel="noopener noreferrer"}, or a terminal with cURL installed.
- A basic understanding of HTTP requests and JSON.
JSONPlaceholder does not require authentication, API keys, or account registration.

## Base URL

```text
https://jsonplaceholder.typicode.com
```
Append the appropriate resource path to the base URL
to access a specific resource.

For example, to retrieve a post with an ID of `1`,
append `/posts/1` to the base URL.

## Make your first API request

In this example, you will retrieve a single post
using its unique identifier.

1. Open Postman and create a new HTTP request.
2. Set the HTTP method to `GET`.
3. Enter the following request URL:

    ```text
    https://jsonplaceholder.typicode.com/posts/1
    ```

4. Select **Send**.
5. Review the status code and response body.

A successful request returns an HTTP `200 OK`
status and a JSON object containing the requested post.
## Example request

```http
GET /posts/1
```

The `/posts/1` endpoint retrieves the post associated
with the unique identifier `1`.

This request does not require authentication,
query parameters, or a request body.

## Example response

**HTTP Status:** `200 OK`

**Content Type:** `application/json`

```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit\nsuscipit recusandae consequuntur expedita et cum..."
}
```

## Understand the response

The response body contains a JSON object representing
a single post. Each field provides information about
the post and its associated user.

| Field | Type | Description |
| --- | --- | --- |
| `userId` | Integer | Unique identifier of the user associated with the post. |
| `id` | Integer | Unique identifier of the post. |
| `title` | String | Title of the post. |
| `body` | String | Text content of the post. |

## Verify your request

To confirm that the request was successful, verify
the following conditions:

- The HTTP status code is `200 OK`.
- The response body contains a valid JSON object.
- The `id` field matches the requested post identifier.
- All four expected fields are present.

### Automated validation

Postman supports automated response validation through
post-response scripts.

Add the following script to the request's
**Scripts > Post-response** tab:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response contains the requested post", function () {
    const response = pm.response.json();
    pm.expect(response.id).to.eql(1);
});

pm.test("Response contains all required fields", function () {
    const response = pm.response.json();
    pm.expect(response).to.have.all.keys(
        "userId", "id", "title", "body"
    );
});
```
Send the request again and review the test results.
All three tests should pass.

## Next steps


[Retrieving resources](guides/retrieving-resources.md)

[Posts API reference](api-reference/posts.md)

[Troubleshooting](troubleshooting.md)