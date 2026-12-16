# REST API endpoints for pull request artifacts

Use the REST API to manage pull request artifacts.

> [!NOTE]
> Most endpoints use `Authorization: Bearer <YOUR-TOKEN>` and `Accept: application/vnd.github+json` headers, plus `X-GitHub-Api-Version: 2026-03-10`. Curl examples below omit these standard headers for brevity.

## List pull request artifacts

```
GET /repos/{owner}/{repo}/pulls/{pull_number}/artifacts
```

Note

This endpoint is in public preview and is subject to change.

Lists artifacts attached to a pull request.
Authentication is required, including for public repositories.
Results are paginated using the page and per_page parameters and Link headers.
By default, returns the newest retained version of each artifact matching the
pull request's current head commit. If an artifact has no matching version,
returns its newest retained version without a commit association instead.
Artifacts with neither are omitted. Both timestamps describe the selected version. Use all to select
the newest retained version of each artifact regardless of commit.

### Parameters

#### Headers

- **`accept`** (string)
  Setting to `application/vnd.github+json` is recommended.

#### Path and query parameters

- **`owner`** (string) (required)
  The account owner of the repository. The name is not case sensitive.

- **`repo`** (string) (required)
  The name of the repository without the `.git` extension. The name is not case sensitive.

- **`pull_number`** (integer) (required)
  The number that identifies the pull request.

- **`commit_oid`** (string)
  `current` (the default) selects the pull request's current head commit.
  A full commit object ID selects that commit's newest retained version of
  each artifact, falling back to its newest retained version without a commit
  association when there is no match. Artifacts with neither are omitted.
  `all` disables filtering, including artifacts without a commit association.
  Default: `current`

- **`page`** (integer)
  The page number of the results to fetch. For more information, see "Using pagination in the REST API."
  Default: `1`

- **`per_page`** (integer)
  The number of results per page (max 100). For more information, see "Using pagination in the REST API."
  Default: `30`

### HTTP response status codes

- **200** - A page of artifacts attached to the pull request.

- **404** - Resource not found

- **422** - Validation failed, or the endpoint has been spammed.

- **503** - Service unavailable

### Code examples

#### Example

**Request:**

```curl
curl -L \
  -X GET \
  https://api.github.com/repos/OWNER/REPO/pulls/PULL_NUMBER/artifacts
```

**Response schema (Status: 200):**

Array of objects:
  * `id`: required, integer, format: int64
  * `number`: required, integer
  * `name`: required, string
  * `type`: required, string
  * `body`: required, string
  * `creator`: required, object:
    * `login`: required, string
    * `id`: required, integer, format: int64
  * `updated_by_actor`: required, object or null:
    * `login`: required, string
    * `id`: required, integer, format: int64
  * `commit_oid`: required, string or null
  * `created_at`: required, string or null, format: date-time
  * `updated_at`: required, string or null, format: date-time

## Get a pull request artifact

```
GET /repos/{owner}/{repo}/pulls/{pull_number}/artifacts/{identifier}
```

Note

This endpoint is in public preview and is subject to change.

Gets any artifact on a pull request by its number, along with a page of its retained versions ordered
from newest to oldest. Authentication is required, including for public repositories.
Artifacts can only be fetched by number: a value that is not made up only of digits returns 404.

### Parameters

#### Headers

- **`accept`** (string)
  Setting to `application/vnd.github+json` is recommended.

#### Path and query parameters

- **`owner`** (string) (required)
  The account owner of the repository. The name is not case sensitive.

- **`repo`** (string) (required)
  The name of the repository without the `.git` extension. The name is not case sensitive.

- **`pull_number`** (integer) (required)
  The number that identifies the pull request.

- **`identifier`** (string) (required)
  The artifact number or name within the pull request. A value made up only of ASCII digits
  is an artifact number, and any other value is an artifact name. Each operation describes
  which forms it accepts.
  Names must start with a letter or number, end with a letter, number, or combining mark,
  and contain only letters, numbers, combining marks, spaces, periods, hyphens, and underscores.
  Names can be at most 231 characters long.

- **`page`** (integer)
  The page number of the results to fetch. For more information, see "Using pagination in the REST API."
  Default: `1`

- **`per_page`** (integer)
  The number of results per page (max 100). For more information, see "Using pagination in the REST API."
  Default: `30`

### HTTP response status codes

- **200** - The requested artifact and a page of its versions.

- **404** - Resource not found

- **422** - Validation failed, or the endpoint has been spammed.

- **503** - Service unavailable

### Code examples

#### Example

**Request:**

```curl
curl -L \
  -X GET \
  https://api.github.com/repos/OWNER/REPO/pulls/PULL_NUMBER/artifacts/IDENTIFIER
```

**Response schema (Status: 200):**

* `artifact`: required, object:
  * `id`: required, integer, format: int64
  * `number`: required, integer
  * `name`: required, string
  * `type`: required, string
  * `body`: required, string
  * `creator`: required, object:
    * `login`: required, string
    * `id`: required, integer, format: int64
  * `updated_by_actor`: required, object or null:
    * `login`: required, string
    * `id`: required, integer, format: int64
  * `commit_oid`: required, string or null
  * `created_at`: required, string or null, format: date-time
  * `updated_at`: required, string or null, format: date-time
* `versions`: required, array of objects:
  * `version`: required, integer
  * `name`: required, string
  * `body`: required, string
  * `commit_oid`: required, string or null
  * `actor`: required, object or null:
    * `login`: required, string
    * `id`: required, integer, format: int64
  * `created_at`: required, string or null, format: date-time
* `has_next_page`: required, boolean

## Create or update a pull request artifact

```
PUT /repos/{owner}/{repo}/pulls/{pull_number}/artifacts/{identifier}
```

Note

This endpoint is in public preview and is subject to change.

Creates or updates the authenticated caller's artifact with the given name on a pull request.
Authentication and permission to write pull request artifacts are required.
Artifacts can only be created or replaced by name: a value made up only of digits returns 422.
Set type to embedded_html and provide HTML source in body to create or update an HTML artifact.
An omitted type defaults to generic on both creation and update.
The type cannot be changed; omitting it when updating an HTML artifact returns a conflict.

### Parameters

#### Headers

- **`accept`** (string)
  Setting to `application/vnd.github+json` is recommended.

#### Path and query parameters

- **`owner`** (string) (required)
  The account owner of the repository. The name is not case sensitive.

- **`repo`** (string) (required)
  The name of the repository without the `.git` extension. The name is not case sensitive.

- **`pull_number`** (integer) (required)
  The number that identifies the pull request.

- **`identifier`** (string) (required)
  The artifact number or name within the pull request. A value made up only of ASCII digits
  is an artifact number, and any other value is an artifact name. Each operation describes
  which forms it accepts.
  Names must start with a letter or number, end with a letter, number, or combining mark,
  and contain only letters, numbers, combining marks, spaces, periods, hyphens, and underscores.
  Names can be at most 231 characters long.

#### Body parameters

- **`type`** (string)
  The immutable artifact type. Omission defaults to generic on both creation and update. HTML artifacts require embedded_html on every create or update request.
  Can be one of: `generic`, `embedded_html`

- **`body`** (string) (required)
  The artifact content in Markdown, or HTML source for embedded_html artifacts.

- **`commit_oid`** (string)
  An optional commit association for the written version.

### HTTP response status codes

- **200** - The updated artifact.

- **201** - The created artifact.

- **400** - Bad Request

- **404** - Resource not found

- **409** - Conflict

- **422** - Validation failed, or the endpoint has been spammed.

- **429** - Artifact writes are temporarily throttled. Retry after the indicated delay.

- **500** - Internal Error

- **503** - Service unavailable

### Code examples

#### Example 1: Status Code 200

**Request:**

```curl
curl -L \
  -X PUT \
  https://api.github.com/repos/OWNER/REPO/pulls/PULL_NUMBER/artifacts/IDENTIFIER \
  -d '{
  "body": "## Results\n\nAll tests passed.",
  "commit_oid": "6dcb09b5b57875f334f61aebed695e2e4193db5e"
}'
```

**Response schema (Status: 200):**

* `id`: required, integer, format: int64
* `number`: required, integer
* `name`: required, string
* `type`: required, string
* `body`: required, string
* `creator`: required, object:
  * `login`: required, string
  * `id`: required, integer, format: int64
* `updated_by_actor`: required, object or null:
  * `login`: required, string
  * `id`: required, integer, format: int64
* `commit_oid`: required, string or null
* `created_at`: required, string or null, format: date-time
* `updated_at`: required, string or null, format: date-time

#### Create an HTML artifact 2: Status Code 200

**Request:**

```curl
curl -L \
  -X PUT \
  https://api.github.com/repos/OWNER/REPO/pulls/PULL_NUMBER/artifacts/IDENTIFIER \
  -d '{
  "type": "embedded_html",
  "body": "<!doctype html><html lang=\"en\"><head><title>Results</title></head><body><h1>All tests passed</h1></body></html>"
}'
```

**Response schema (Status: 200):**

* `id`: required, integer, format: int64
* `number`: required, integer
* `name`: required, string
* `type`: required, string
* `body`: required, string
* `creator`: required, object:
  * `login`: required, string
  * `id`: required, integer, format: int64
* `updated_by_actor`: required, object or null:
  * `login`: required, string
  * `id`: required, integer, format: int64
* `commit_oid`: required, string or null
* `created_at`: required, string or null, format: date-time
* `updated_at`: required, string or null, format: date-time

#### Example 3: Status Code 201

**Request:**

```curl
curl -L \
  -X PUT \
  https://api.github.com/repos/OWNER/REPO/pulls/PULL_NUMBER/artifacts/IDENTIFIER \
  -d '{
  "body": "## Results\n\nAll tests passed.",
  "commit_oid": "6dcb09b5b57875f334f61aebed695e2e4193db5e"
}'
```

**Response schema (Status: 201):**

* `id`: required, integer, format: int64
* `number`: required, integer
* `name`: required, string
* `type`: required, string
* `body`: required, string
* `creator`: required, object:
  * `login`: required, string
  * `id`: required, integer, format: int64
* `updated_by_actor`: required, object or null:
  * `login`: required, string
  * `id`: required, integer, format: int64
* `commit_oid`: required, string or null
* `created_at`: required, string or null, format: date-time
* `updated_at`: required, string or null, format: date-time

#### Create an HTML artifact 4: Status Code 201

**Request:**

```curl
curl -L \
  -X PUT \
  https://api.github.com/repos/OWNER/REPO/pulls/PULL_NUMBER/artifacts/IDENTIFIER \
  -d '{
  "type": "embedded_html",
  "body": "<!doctype html><html lang=\"en\"><head><title>Results</title></head><body><h1>All tests passed</h1></body></html>"
}'
```

**Response schema (Status: 201):**

* `id`: required, integer, format: int64
* `number`: required, integer
* `name`: required, string
* `type`: required, string
* `body`: required, string
* `creator`: required, object:
  * `login`: required, string
  * `id`: required, integer, format: int64
* `updated_by_actor`: required, object or null:
  * `login`: required, string
  * `id`: required, integer, format: int64
* `commit_oid`: required, string or null
* `created_at`: required, string or null, format: date-time
* `updated_at`: required, string or null, format: date-time

## Update a pull request artifact

```
PATCH /repos/{owner}/{repo}/pulls/{pull_number}/artifacts/{identifier}
```

Note

This endpoint is in public preview and is subject to change.

Updates the content or commit association of any artifact on a pull request by its number, or of the
authenticated caller's own artifact by its exact name. Each update adds a new version.
The caller must have write access. The artifact's name and type cannot be changed.
When updating by name, returns 404 if no artifact matches both the name and creator, or 409 without
updating anything if multiple artifacts match.

### Parameters

#### Headers

- **`accept`** (string)
  Setting to `application/vnd.github+json` is recommended.

#### Path and query parameters

- **`owner`** (string) (required)
  The account owner of the repository. The name is not case sensitive.

- **`repo`** (string) (required)
  The name of the repository without the `.git` extension. The name is not case sensitive.

- **`pull_number`** (integer) (required)
  The number that identifies the pull request.

- **`identifier`** (string) (required)
  The artifact number or name within the pull request. A value made up only of ASCII digits
  is an artifact number, and any other value is an artifact name. Each operation describes
  which forms it accepts.
  Names must start with a letter or number, end with a letter, number, or combining mark,
  and contain only letters, numbers, combining marks, spaces, periods, hyphens, and underscores.
  Names can be at most 231 characters long.

#### Body parameters

- **`body`** (string)
  The new artifact content in Markdown, or HTML source for embedded_html artifacts.

- **`commit_oid`** (string)
  A commit association for the new version. When omitted, the new version keeps the
  previous version's commit association.

### HTTP response status codes

- **200** - The updated artifact.

- **400** - Bad Request

- **404** - Resource not found

- **409** - Conflict

- **422** - Validation failed, or the endpoint has been spammed.

- **429** - Artifact writes are temporarily throttled. Retry after the indicated delay.

- **503** - Service unavailable

### Code examples

#### Example

**Request:**

```curl
curl -L \
  -X PATCH \
  https://api.github.com/repos/OWNER/REPO/pulls/PULL_NUMBER/artifacts/IDENTIFIER \
  -d '{
  "body": "## Results\n\nAll tests passed.",
  "commit_oid": "6dcb09b5b57875f334f61aebed695e2e4193db5e"
}'
```

**Response schema (Status: 200):**

Same response schema as [Create or update a pull request artifact](#create-or-update-a-pull-request-artifact).

## Delete a pull request artifact

```
DELETE /repos/{owner}/{repo}/pulls/{pull_number}/artifacts/{identifier}
```

Note

This endpoint is in public preview and is subject to change.

Deletes any artifact on a pull request by its number, or the authenticated caller's own artifact by its exact name.
The caller must have write access.
When deleting by name, returns 404 if no artifact matches both the name and
creator, or 409 without deleting anything if multiple artifacts match.

### Parameters

#### Headers

- **`accept`** (string)
  Setting to `application/vnd.github+json` is recommended.

#### Path and query parameters

- **`owner`** (string) (required)
  The account owner of the repository. The name is not case sensitive.

- **`repo`** (string) (required)
  The name of the repository without the `.git` extension. The name is not case sensitive.

- **`pull_number`** (integer) (required)
  The number that identifies the pull request.

- **`identifier`** (string) (required)
  The artifact number or name within the pull request. A value made up only of ASCII digits
  is an artifact number, and any other value is an artifact name. Each operation describes
  which forms it accepts.
  Names must start with a letter or number, end with a letter, number, or combining mark,
  and contain only letters, numbers, combining marks, spaces, periods, hyphens, and underscores.
  Names can be at most 231 characters long.

### HTTP response status codes

- **204** - A header with no content is returned.

- **404** - Resource not found

- **409** - Conflict

- **422** - Validation failed, or the endpoint has been spammed.

- **429** - Artifact writes are temporarily throttled. Retry after the indicated delay.

- **503** - Service unavailable

### Code examples

#### Example

**Request:**

```curl
curl -L \
  -X DELETE \
  https://api.github.com/repos/OWNER/REPO/pulls/PULL_NUMBER/artifacts/IDENTIFIER
```

**Response schema (Status: 204):**