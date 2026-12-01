# API Overview

## Introduction
JSONPlaceholder is a free, publicly accessible REST API that provides simulated data for development and testing purposes. It allows developers to experiment with API requests, create application prototypes, demonstrate functionality in tutorials and documentation, and test integrations without configuring a backend service or database.

## Common use cases
JSONPlaceholder can be used for:

1. Prototyping applications.
2. Testing API integrations.
3. Developing frontend applications independently of a backend.
4. Demonstrating API functionality in technical documentation.
5. Learning and experimenting with REST APIs.

## Available resources
JSONPlaceholder provides six predefined resource collections.

| Resource | Endpoint | Records |
| -------- | -------- | ------: |
| Posts    | `/posts` |     100 |
| Comments | `/comments` |  500 |
| Albums   | `/albums` |    100 |
| Photos   | `/photos` |  5,000 |
| Todos    | `/todos` |     200 |
| Users    | `/users` |      10 |

Individual resources can be retrieved by appending their unique
identifier to the corresponding endpoint. For example, using a HTTP ```GET``` request in an API client (such as Postman) with the following URL:

```
https://jsonplaceholder.typicode.com/posts/10
```
## Resource relationships
Resources are associated through unique identifiers, establishing one-to-many relationships between datasets.

- Users have posts, albums, and todos.
- Posts have comments.
- Albums have photos.

Related records can be retrieved using nested endpoints or query parameters.

## Authentication and access
JSONPlaceholder does not require authentication or account registration. All endpoints are publicly accessible without API keys, access tokens, or user credentials.

HTTPS is recommended when submitting requests.

**Base URL:** ```https://jsonplaceholder.typicode.com```

## Supported HTTP methods
The API supports standard HTTP methods for performing CRUD (Create, Read, Update, Delete) operations

| Method   | Description                            |
| -------- | -------------------------------------- |
| `GET`    | Retrieve one or more resources.        |
| `POST`   | Create a new resource.                 |
| `PUT`    | Replace an existing resource.          |
| `PATCH`  | Partially update an existing resource. |
| `DELETE` | Remove an existing resource.           |

## Request and response formats
JSONPlaceholder uses JSON (JavaScript Object Notation) for exchanging structured data.

Requests containing a JSON payload should include the following HTTP header:

**Content-Type**: application/json

Responses include an HTTP status code and, where applicable, a JSON-formatted response body.

## API limitations
JSONPlaceholder is designed for development and testing rather than production environments.

- Write operations are not persistent.
- Available datasets are predefined.
- Authentication and authorization workflows are not supported.
- Nested resource routes are limited to one level.

Applications that require persistent storage, secure access, or custom datasets should use a dedicated backend service.

## Next steps
Now that you are familiar with the API's structure and capabilities, explore the following guides to begin interacting with its resources: