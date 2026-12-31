# Repository template

![Repository template by kettarry](docs/media/banner.svg)

[![CI: GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-0969da?style=flat)](.github/workflows/ci.yml)

**English** · [Русский](README.ru.md) | [Create a repository](#create-a-repository) · [README starter](docs/readme-starter.md) · [CI](#checks)

Start a project with a shared CI workflow and a README that shows what the project does before asking people to install it.

## Create a repository

Sign in with `gh auth login` as `kettarry` and install `jq`. Choose **one** command in the [defaults checkout](https://github.com/kettarry/.github#create-a-repository):

```sh
gh repo clone kettarry/.github kettarry-defaults
cd kettarry-defaults
./scripts/new-repo --public my-project
# Or, for a private project on GitHub Pro:
# ./scripts/new-repo --private my-project
```

**Use this template** only copies files. For an untouched template commit, use `--resume` (public) or `--resume-private` (private) to finish setup. Do not use these modes to migrate an existing project.

## Make it yours

1. Copy the [README starter](docs/readme-starter.md) into `README.md`. Edit the title, subtitle and colors in [banner.svg](docs/media/banner.svg) or replace it with your own artwork. Use the [badge block](docs/readme-starter.md#badges) under the banner in both languages. This template links to the workflow file so copied READMEs never show another project’s build status.
2. Show a real task with a screenshot or command and its output. Link to the actual download or quick start. Remove unused sections, starter files and links before publishing.
3. Use English by default for all public content, including documentation, issues, PR titles and descriptions, commit messages and release notes. Keep Russian as a separate localization in `README.ru.md` and `*.ru.md` guides. Link both versions to each other.

## Checks

The [shared action](https://github.com/kettarry/.github/tree/main/actions/ci) checks workflows and scans Git history on every PR and push to `main`. For a [known lightweight diff](https://github.com/kettarry/.github/blob/main/actions/ci/scope.py) (READMEs, documentation, images or repository metadata), it checks whitespace without running `make ci`. Code, mixed changes, unknown paths, missing history and manual runs get full checks. The template does not subscribe to tag pushes. If a release workflow calls this action on a tag, it runs full checks. Local `make ci` still runs everything.

Keep `fetch-depth: 0`. For extra builds, expose the action’s `docs_only` output on the CI job and use `needs: ci` with `if: needs.ci.outputs.docs_only != 'true'` on the build job. Never filter the required workflow itself. A documentation edit needs no version bump or release.

Keep the required `CI gate` and put project checks in `make ci`. If a document is a build input, exclude it from the fast path in the project wrapper before using this template.

[Dependabot](.github/dependabot.yml) checks GitHub Actions weekly. Add the package ecosystems your project uses. Only `@kettarry` authorizes merges in public repositories, including shared CI updates. Squash each PR and delete its source branch after merging.

GitHub inherits the security policy and issue and PR templates from [kettarry/.github](https://github.com/kettarry/.github) unless the project provides its own.
