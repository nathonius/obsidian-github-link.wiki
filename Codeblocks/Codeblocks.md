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

See [Codeblock Reference](#codeblock-reference) for details or [Codeblock Examples](#codeblock-examples) for more.

# Codeblock Reference

The codeblock should use `github-query` as its language, and supports the following options regardless of query type:

| Option       | Values                            | Description                                                                                                                                                                                       |
| ------------ | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `outputType` | `table`                           | Required. Only table is currently supported.                                                                                                                                                      |
| `queryType`  | `issue` or `pull-request`           | Required.                                                                                                                                                                                         |
| `columns`    | See Supported Columns list below. | Optional. Should be an array of values. Adding one value overrides the default set.                                                                                                                                                           |
| `query`      | A valid GitHub search query.      | Required for custom queries, overrides some other params. See the [GitHub docs](https://docs.github.com/en/search-github/searching-on-github/searching-issues-and-pull-requests) for more information. |
| `per_page`  | Integer.                                                         | Optional. Number of items to return per-page. Default value can be configured in plugin settings.                                                              |
| `page`      | Integer.                                                         | Optional. Page of results to use.                                                                          |
| `org` | Name of a user or organization. | Optional for some queries, required for others. Plugin will attempt to guess the org to use based on plugin settings, or use the default account. |
| `repo` | Name of a repo. | Required for most queries. If listing assigned issues or pull requests, or using a custom query, can be omitted. |
# Codeblock Examples

TODO