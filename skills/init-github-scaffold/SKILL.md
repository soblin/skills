---
name: init-github-scaffold
description: Use this skill to scaffold the `.github/` directory of a new or existing GitHub repository, when the user asks to add a PR template, dependabot, or basic CI workflows. It writes `pull_request_template.md`, `dependabot.yml`, and GitHub Actions workflows that check DCO sign-off, run pre-commit, and validate Conventional Commits PR titles. Templates are bundled in this skill's `templates/` directory.
---

# init-github-scaffold

This skill creates the following files under `.github/` in the current repository, from the templates in `${CLAUDE_SKILL_DIR}/templates/`.

`${CLAUDE_SKILL_DIR}` is the directory that contains this `SKILL.md`. If your agent does not expand the variable, resolve `templates/` relative to this file instead.

## Templates

| File                                   | Purpose                                                                                                                                                          |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dependabot.yml`                       | Enables dependabot. The template only contains the `github-actions` entry, which updates the actions used by the workflows below.                                |
| `pull_request_template.md`             | The template for the PR body.                                                                                                                                    |
| `workflows/dco.yaml`                   | The `DCO` workflow, which checks that every commit has a `Signed-off-by` line (`git commit --signoff`). Commits by `dependabot` and `pre-commit-ci` are skipped. |
| `workflows/pre-commit.yaml`            | The `pre-commit` workflow, which runs the hooks of `.pre-commit-config.yaml` and pushes their autofixes to the PR with pre-commit.ci lite.                       |
| `workflows/semantic-pull-request.yaml` | The `semantic-pull-request` workflow, which checks that the PR title follows Conventional Commits.                                                               |

## Workflow

### 1. Inspect the repository

1. Check which of the files in [Templates](#templates) already exist under `.github/`
2. Check whether the repository has a `.pre-commit-config.yaml`

### 2. Select the files

By default, select every template file that does not exist yet. If the user asks for specific files, select only those.

Exclude `workflows/pre-commit.yaml` when the repository has no `.pre-commit-config.yaml`, because the workflow fails without it. Tell the user that the `init-pre-commit` skill can create the config, and add the workflow after it.

Do not overwrite an existing file. If an existing file lacks something that this skill would add, such as the `pre-commit` entry of `dependabot.yml`, show the user the difference and edit the file only after the user agrees.

### 3. Copy and customize the templates

Copy the selected files to `.github/` with the same directory structure, then customize them for the repository.

#### dependabot.yml

If the repository has a `.pre-commit-config.yaml`, append the `pre-commit` entry to `updates`:

```yaml
- package-ecosystem: pre-commit
  directory: /
  schedule:
    interval: weekly
  commit-message:
    prefix: chore(deps)
  groups:
    pre-commit:
      patterns:
        - "*"
  ignore:
    - dependency-name: "*"
      update-types:
        - version-update:semver-patch
```

#### workflows/semantic-pull-request.yaml

The `types` input lists the allowed Conventional Commits types. Keep the default list unless the repository already uses other types, such as `build` or `revert`, in its commit history.

### 4. Report to the user

List the files that were added or changed, and tell the user the manual steps that the files need:

- `workflows/pre-commit.yaml`: install the [pre-commit.ci lite](https://github.com/apps/pre-commit-ci-lite) GitHub App on the repository, or the autofix step fails
- `workflows/dco.yaml`: every commit must be made with `git commit --signoff`
- To block merging on these checks, add them as required status checks in the branch protection rules
