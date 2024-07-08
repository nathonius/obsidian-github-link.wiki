A table of issues or PRs can be dynamically rendered within a note. For example, the following codeblock produces a table of the latest 5 issues in this repository:

````
```github-query
outputType: table
queryType: issue
org: nathonius
repo: obsidian-github-link
per_page: 5
```
````

<img width="717" alt="TableExample1" src="https://github.com/nathonius/obsidian-github-link/assets/4851889/de0bb532-e253-4e98-acc9-77bbe88126e2">

See [Codeblock Reference](#codeblock-reference) for details.

# Codeblock reference

The codeblock should use `github-query` as its language, must be a valid YAML codeblock, and supports the following options regardless of query type:

| Option       | Values                            | Description                                                                         |
| ------------ | --------------------------------- | ----------------------------------------------------------------------------------- |
| `outputType` | `table`                           | Required. Only table is currently supported.                                        |
| `queryType`  | `issue` or `pull-request`         | Required.                                                                           |
| `columns`    | See list below. Unsupported fields can be accessed via standard javascript notation, ie `labels.0.name`. | Optional. Should be an array of values. Adding one value overrides the default set. |

The following column options are currently supported:

| Column | Notes |
| --- | --- |
| `number` | Link to the issue / PR |
| `repo` | Link to the repository |
| `author` | Author's name and avatar |
| `assignee` | Assignee's name and avatar |
| `created` | Created date |
| `updated` | Updated date |
| `closed` | Closed date |
| `labels` | A list of the labels assigned to the issue / PR |
| `status` | Status of the issue or PR. |
| `pr` | **Issue only.** A link to the open PR for this issue if one exists. |

## List my assigned issues

**Note:** this requires a valid token.

| Option      | Values                                                           | Description                                                                                                |
| ----------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `org`       | Name of a user or organization.                                  | Optional. Will use token for default account if not given.                                                 |
| `filter`    | `assigned`, `created`, `mentioned`, `subscribed`, `repos`, `all` | Optional. What type of issues to return. `all` and `repos` return all issues, regardless of participation. |
| `state`     | `open`, `closed`, `all`                                          | Optional. Default is `open`.                                                                               |
| `labels`    | Label or array of issue labels.                                  | Optional. Only matching issues will be included.                                                           |
| `sort`      | `created`, `updated`, `comments`                                 | Optional.                                                                                                  |
| `direction` | `desc`, `asc`                                                    | Optional.                                                                                                  |
| `since`     | `YYYY-MM-DDTHH:MM:SSZ`                                           | Optional. Minimum update date, in full ISO format.                                                         |
| `per_page`  | Integer.                                                         | Optional. Number of items to return per-page. Default can be configured in plugin settings.                |
| `page`      | Integer.                                                         | Page of results to use.                                                                                    |

### Examples
#### Most recent open assigned issues

````
```github-query
outputType: table
queryType: issue
```
````
#### Most recently closed assigned issues

````
```github-query
outputType: table
queryType: issue
state: closed
sort: updated
```
````

## List issues for repo

**Note:** results may include both issues and pull requests

| Option      | Values                                          | Description                                                                                 |
| ----------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `org`       | Name of a user or organization.                 | Required.                                                                                   |
| `repo`      | Repository name.                                | Required.                                                                                   |
| `milestone` | Issue milestone, milestone number, `*`, `none`. | Optional.                                                                                   |
| `state`     | `open`, `closed`, `all`                         | Optional.                                                                                   |
| `assignee`  | Name of a user, `*`, `none`.                    | Optional.                                                                                   |
| `creator`   | Name of a user.                                 | Optional.                                                                                   |
| `mentioned` | Name of a user.                                 | Optional.                                                                                   |
| `labels`    | Label or array of issue labels.                 | Optional. Only matching issues will be included.                                            |
| `sort`      | `created`, `updated`, `comments`                | Optional.                                                                                   |
| `direction` | `desc`, `asc`                                   | Optional.                                                                                   |
| `since`     | `YYYY-MM-DDTHH:MM:SSZ`                          | Optional. Minimum update date, in full ISO format.                                          |
| `per_page`  | Integer.                                        | Optional. Number of items to return per-page. Default can be configured in plugin settings. |
| `page`      | Integer.                                        | Optional. Page of results to use.                                                           |
### Examples
#### Most recently created issues for repo
````
```github-query
outputType: table
queryType: issue
org: nathonius
repo: obsidian-github-link
```
````

#### Issues for repo with no assignee
````
```github-query
outputType: table
queryType: issue
org: nathonius
repo: obsidian-github-link
state: all
assignee: none
```
````

#### Recently closed issues for repo with pull request included
````
```github-query
outputType: table
queryType: issue
org: nathonius
repo: obsidian-github-link
state: closed
columns: [number, title, pr]
```
````

## List pull requests for repo

| Option      | Values                                             | Description                                                                                 |
| ----------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `org`       | Name of a user or organization.                    | Required.                                                                                   |
| `repo`      | Repository name.                                   | Required.                                                                                   |
| `state`     | `open`, `closed`, `all`                            | Optional.                                                                                   |
| `head`      | `user:ref-name` or `org:ref-name`.                 | Optional. Filter to head user or org with branch name.                                      |
| `base`      | `branch-name-base`                                 | Optional. Filter by base branch name.                                                       |
| `sort`      | `created`, `updated`, `popularity`, `long-running` | Optional.                                                                                   |
| `direction` | `desc`, `asc`                                      | Optional. Sets sort order.                                                                  |
| `per_page`  | Integer.                                           | Optional. Number of items to return per-page. Default can be configured in plugin settings. |
| `page`      | Integer.                                           | Page of results to use.                                                                     |
### Examples
#### Most recent pull requests for repo

````
```github-query
outputType: table
queryType: pull-request
org: nathonius
repo: obsidian-github-link
state: all
```
````

## Advanced Queries

GitHub link supports arbitrary queries for issues and pull requests. See the [GitHub documentation](https://docs.github.com/en/search-github/searching-on-github/searching-issues-and-pull-requests) on the subject for details.

### Open pull requests needing my review
````
```github-query
outputType: table
queryType: pull-request
query: repo:nathonius/obsidian-github-link is:pr state:open review:required -reviewed-by:@me
```
````