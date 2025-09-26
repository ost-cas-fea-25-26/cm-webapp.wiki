# Style vocabulary

All guidelines have a consistent presentation, with each escribing either a good or bad practice.

The wording of each guideline indicates how strong the recommendation is:

> **Do** guidelines should nearly always be followed.
> There needs to be a really unusual case for breaking a Do guideline.

> **Consider** guidelines should generally be followed.
> It is possible to deviate from a Consider guideline if the meaning behind the
> guideline has been fully understood and there is a good reason to do so.

> **Avoid** guidelines indicates something almost never should be done.

> **Why?** explains the reasoning of the guideline.

# 1. Commit Guidlines

## 1.1 **DO** use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)

> **Why?** This makes your commit history easy to read and understand for any developer.

> **Why?** With tools like semantic-release or standard-version, you can auto-generate changelogs from commits — no need to manually write release notes.

> **Why?** This keeps your releases aligned with Semantic Versioning

> **Note:** Here is a list of all [types](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional)

Example:
```
feat: add this awesome feature
fix: fixed this bug
chore: done this
```

## 1.2 **DO** use `feature/<initials>/<branch-name>`

> **Why?** Using initials in the feature name makes it easily visible who created the branch.

## §1.3 **AVOID** direct commits to `master` / `main` or `develop` branches

> **Why?** Using feature branches and pull requests with code reviews instead of committing directly
> to protected branches helps to ensure minimal code quality and avoid breaking builds.

## §1.4 **DO** develop all changes (features & bugfixes) on feature branches

> **Why?** Using feature branches allows to ensure minimal code quality through code reviews.

# Coding Guidlines

