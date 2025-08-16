# Conventional Commits
* based on [this spec](https://www.conventionalcommits.org/en/v1.0.0/#specification)
## Structure
```
<type>[optional scope]: <description>
[optional body]
[optional footer(s)]
```

## Types
* fix: a commit of the type `fix` patches a bug in your codebase (this correlates with [PATCH](http://semver.org/#summary) in Semantic Versioning).
* feat: a commit of the type `feat` introduces a new feature to the codebase (this correlates with [MINOR](http://semver.org/#summary) in Semantic Versioning).
* build:
* chore:
* ci: 
* docs:
* style:
* refactor:
* perf:
* test:

* [@commitlint/config-conventional](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional) 
* based on the [Angular convention](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)

## Scope
*  A scope may be provided to a commit’s type, to provide additional contextual information and is contained within parenthesis, e.g., feat(parser): add ability to parse arrays.

## Footers
* BREAKING CHANGE: a commit that has a footer `BREAKING CHANGE:`, or appends a `!` after the `type/scope`, introduces a breaking API change (correlating with [MAJOR](http://semver.org/#summary) in Semantic Versioning). A BREAKING CHANGE can be part of commits of any type.

* footers other than BREAKING CHANGE: <description> may be provided and follow a convention similar to [git trailer format](https://git-scm.com/docs/git-interpret-trailers).


