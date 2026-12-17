# REST API endpoints for {% data variables.product.prodname_dependabot %} updates

Use the REST API to trigger and monitor Dependabot version updates for a repository.

> [!NOTE]
> Most endpoints use `Authorization: Bearer <YOUR-TOKEN>` and `Accept: application/vnd.github+json` headers, plus `X-GitHub-Api-Version: 2026-03-10`. Curl examples below omit these standard headers for brevity.

## Trigger a Dependabot version update

```
POST /repos/{owner}/{repo}/dependabot/updates
```

Starts a Dependabot version update for one dependabot.yml entry, identified by its package ecosystem, a directory it covers, and its target branch. The job checks every directory of the entry.
If the entry's latest version update job is unfinished or started in the last minute, that job is returned instead of starting a new one.
Entries that belong to a multi-ecosystem group can't be updated on their own. Use "Trigger Dependabot version updates for a multi-ecosystem group" instead.
OAuth app tokens and personal access tokens (classic) need the repo scope to use this endpoint, or the public_repo scope for a public repository.

### Parameters

#### Headers

- **`accept`** (string)
  Setting to `application/vnd.github+json` is recommended.

#### Path and query parameters

- **`owner`** (string) (required)
  The account owner of the repository. The name is not case sensitive.

- **`repo`** (string) (required)
  The name of the repository without the `.git` extension. The name is not case sensitive.

#### Body parameters

- **`package_ecosystem`** (string) (required)
  The entry's `package-ecosystem` in `dependabot.yml`, for example `npm` or `github-actions`.

- **`directory`** (string) (required)
  A directory the entry covers, through its `directory` or `directories`. Use `/` for the repository root.

- **`target_branch`** (string)
  The entry's `target-branch`. Defaults to the repository's default branch.

### HTTP response status codes

- **200** - A job that has finished was returned instead of starting a new one

- **201** - A new job was started

- **202** - A job that's still queued or running was returned instead of starting a new one

- **401** - Requires authentication

- **403** - Forbidden

- **404** - Resource not found

- **422** - Validation failed, or the endpoint has been spammed.

- **429** - Too many requests.

- **503** - Service unavailable

### Code examples

#### Example 1: Status Code 200

**Request:**

```curl
curl -L \
  -X POST \
  https://api.github.com/repos/OWNER/REPO/dependabot/updates \
  -d '{
  "package_ecosystem": "npm",
  "directory": "/"
}'
```

**Response schema (Status: 200):**

* `job_id`: required, integer
* `update_config_id`: required, integer
* `status`: required, string, enum: `queued`, `in_progress`, `completed`, `completed_with_errors`, `failed`, `cancelled`
* `finished_at`: required, string or null, format: date-time
* `trigger`: required, string, enum: `api`, `schedule`, `button`, `config_change`, `unknown`
* `package_ecosystem`: required, string or null
* `directories`: required, array of string
* `target_branch`: required, string
* `multi_ecosystem_group`: required, string or null
* `pull_requests`: required, array of integer
* `errors`: required, array of objects:
  * `type`: required, string
  * `message`: required, string
* `html_url`: required, string, format: uri

#### Example 2: Status Code 201

**Request:**

```curl
curl -L \
  -X POST \
  https://api.github.com/repos/OWNER/REPO/dependabot/updates \
  -d '{
  "package_ecosystem": "npm",
  "directory": "/"
}'
```

**Response schema (Status: 201):**

* `job_id`: required, integer
* `update_config_id`: required, integer
* `status`: required, string, enum: `queued`, `in_progress`, `completed`, `completed_with_errors`, `failed`, `cancelled`
* `finished_at`: required, string or null, format: date-time
* `trigger`: required, string, enum: `api`, `schedule`, `button`, `config_change`, `unknown`
* `package_ecosystem`: required, string or null
* `directories`: required, array of string
* `target_branch`: required, string
* `multi_ecosystem_group`: required, string or null
* `pull_requests`: required, array of integer
* `errors`: required, array of objects:
  * `type`: required, string
  * `message`: required, string
* `html_url`: required, string, format: uri

#### Example 3: Status Code 202

**Request:**

```curl
curl -L \
  -X POST \
  https://api.github.com/repos/OWNER/REPO/dependabot/updates \
  -d '{
  "package_ecosystem": "npm",
  "directory": "/"
}'
```

**Response schema (Status: 202):**

* `job_id`: required, integer
* `update_config_id`: required, integer
* `status`: required, string, enum: `queued`, `in_progress`, `completed`, `completed_with_errors`, `failed`, `cancelled`
* `finished_at`: required, string or null, format: date-time
* `trigger`: required, string, enum: `api`, `schedule`, `button`, `config_change`, `unknown`
* `package_ecosystem`: required, string or null
* `directories`: required, array of string
* `target_branch`: required, string
* `multi_ecosystem_group`: required, string or null
* `pull_requests`: required, array of integer
* `errors`: required, array of objects:
  * `type`: required, string
  * `message`: required, string
* `html_url`: required, string, format: uri

## Trigger Dependabot version updates for a multi-ecosystem group

```
POST /repos/{owner}/{repo}/dependabot/updates/multi-ecosystem-groups/{group_name}
```

Starts Dependabot version updates for every member of a multi-ecosystem group in dependabot.yml, together, so the group's combined pull request is created or updated.
If the group's latest jobs are unfinished or started in the last minute, those jobs are returned instead of starting new ones.
OAuth app tokens and personal access tokens (classic) need the repo scope to use this endpoint, or the public_repo scope for a public repository.

### Parameters

#### Headers

- **`accept`** (string)
  Setting to `application/vnd.github+json` is recommended.

#### Path and query parameters

- **`owner`** (string) (required)
  The account owner of the repository. The name is not case sensitive.

- **`repo`** (string) (required)
  The name of the repository without the `.git` extension. The name is not case sensitive.

- **`group_name`** (string) (required)
  The name of the multi-ecosystem group, as set under `multi-ecosystem-groups` in `dependabot.yml`.

### HTTP response status codes

- **200** - Jobs that have all finished were returned instead of starting new ones

- **201** - A new job was started

- **202** - Jobs that aren't all finished were returned instead of starting new ones

- **401** - Requires authentication

- **403** - Forbidden

- **404** - Resource not found

- **422** - Validation failed, or the endpoint has been spammed.

- **429** - Too many requests.

- **503** - Service unavailable

### Code examples

#### Example 1: Status Code 200

**Request:**

```curl
curl -L \
  -X POST \
  https://api.github.com/repos/OWNER/REPO/dependabot/updates/multi-ecosystem-groups/GROUP_NAME
```

**Response schema (Status: 200):**

* `multi_ecosystem_group`: required, string
* `jobs`: required, array of `Dependabot update job`:
  * `job_id`: required, integer
  * `update_config_id`: required, integer
  * `status`: required, string, enum: `queued`, `in_progress`, `completed`, `completed_with_errors`, `failed`, `cancelled`
  * `finished_at`: required, string or null, format: date-time
  * `trigger`: required, string, enum: `api`, `schedule`, `button`, `config_change`, `unknown`
  * `package_ecosystem`: required, string or null
  * `directories`: required, array of string
  * `target_branch`: required, string
  * `multi_ecosystem_group`: required, string or null
  * `pull_requests`: required, array of integer
  * `errors`: required, array of objects:
    * `type`: required, string
    * `message`: required, string
  * `html_url`: required, string, format: uri

#### Example 2: Status Code 201

**Request:**

```curl
curl -L \
  -X POST \
  https://api.github.com/repos/OWNER/REPO/dependabot/updates/multi-ecosystem-groups/GROUP_NAME
```

**Response schema (Status: 201):**

* `multi_ecosystem_group`: required, string
* `jobs`: required, array of `Dependabot update job`:
  * `job_id`: required, integer
  * `update_config_id`: required, integer
  * `status`: required, string, enum: `queued`, `in_progress`, `completed`, `completed_with_errors`, `failed`, `cancelled`
  * `finished_at`: required, string or null, format: date-time
  * `trigger`: required, string, enum: `api`, `schedule`, `button`, `config_change`, `unknown`
  * `package_ecosystem`: required, string or null
  * `directories`: required, array of string
  * `target_branch`: required, string
  * `multi_ecosystem_group`: required, string or null
  * `pull_requests`: required, array of integer
  * `errors`: required, array of objects:
    * `type`: required, string
    * `message`: required, string
  * `html_url`: required, string, format: uri

#### Example 3: Status Code 202

**Request:**

```curl
curl -L \
  -X POST \
  https://api.github.com/repos/OWNER/REPO/dependabot/updates/multi-ecosystem-groups/GROUP_NAME
```

**Response schema (Status: 202):**

* `multi_ecosystem_group`: required, string
* `jobs`: required, array of `Dependabot update job`:
  * `job_id`: required, integer
  * `update_config_id`: required, integer
  * `status`: required, string, enum: `queued`, `in_progress`, `completed`, `completed_with_errors`, `failed`, `cancelled`
  * `finished_at`: required, string or null, format: date-time
  * `trigger`: required, string, enum: `api`, `schedule`, `button`, `config_change`, `unknown`
  * `package_ecosystem`: required, string or null
  * `directories`: required, array of string
  * `target_branch`: required, string
  * `multi_ecosystem_group`: required, string or null
  * `pull_requests`: required, array of integer
  * `errors`: required, array of objects:
    * `type`: required, string
    * `message`: required, string
  * `html_url`: required, string, format: uri

## Get a Dependabot version update job

```
GET /repos/{owner}/{repo}/dependabot/updates/{update_job_id}
```

Gets the status of a Dependabot version update job, the pull requests it published, and what it ran against.
Requires write access to the repository, the same as the job's page on GitHub.
OAuth app tokens and personal access tokens (classic) need the repo scope to use this endpoint, or the public_repo scope for a public repository.

### Parameters

#### Headers

- **`accept`** (string)
  Setting to `application/vnd.github+json` is recommended.

#### Path and query parameters

- **`owner`** (string) (required)
  The account owner of the repository. The name is not case sensitive.

- **`repo`** (string) (required)
  The name of the repository without the `.git` extension. The name is not case sensitive.

- **`update_job_id`** (integer) (required)
  The ID of the Dependabot version update job.
  You can find this at the end of the URL for the job on GitHub, or in the `job_id` field of the job.

### HTTP response status codes

- **200** - OK

- **401** - Requires authentication

- **403** - Forbidden

- **404** - Resource not found

- **503** - Service unavailable

### Code examples

#### Example

**Request:**

```curl
curl -L \
  -X GET \
  https://api.github.com/repos/OWNER/REPO/dependabot/updates/UPDATE_JOB_ID
```

**Response schema (Status: 200):**

Same response schema as [Trigger a Dependabot version update](#trigger-a-dependabot-version-update).