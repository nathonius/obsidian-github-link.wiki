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

![TableExample1.png](./assets/TableExample1.png)
See [[Codeblock Reference]] for details or [[Codeblock Examples]] for more examples.