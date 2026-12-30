# Repository template

![Repository template by kettarry](docs/media/banner.svg)

[![CI: GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-0969da?style=flat)](.github/workflows/ci.yml)

**English** · [Русский](README.ru.md) | [Create a repository](#create-a-repository) · [README starter](docs/readme-starter.md) · [CI](#checks)

Start a project with a shared CI workflow and a README that shows what the project does before asking people to install it.

## Create a repository

For a **public** project under `kettarry`, install GitHub CLI and `jq`, sign in with `gh auth login` and replace `my-project` with the repository name. You need permission to create and administer repositories.

```sh
gh repo clone kettarry/.github kettarry-defaults
cd kettarry-defaults
./scripts/new-repo --public my-project
```

This applies the [security settings and branch rules](https://github.com/kettarry/.github#create-a-repository) as well as copying the files. **Use this template** only copies files. If you already created the public repository from this template, run `./scripts/new-repo --resume my-project` from `kettarry-defaults` instead.

## Make it yours

1. Copy the [README starter](docs/readme-starter.md) into `README.md`. Edit the title, subtitle and colors in [banner.svg](docs/media/banner.svg) or replace it with your own artwork. Use the [badge block](docs/readme-starter.md#badges) under the banner in both languages. This template links to the workflow file so copied READMEs never show another project’s build status.
2. Show a real task with a screenshot or command and its output. Link to the actual download or quick start. Remove unused sections, starter files and links before publishing.
3. Use English by default for all public content, including documentation, issues, PR titles and descriptions, commit messages and release notes. Keep Russian as a separate localization in `README.ru.md` and `*.ru.md` guides. Link both versions to each other.

## Checks

`CI gate` runs on pull requests and pushes to `main`. It runs actionlint, scans Git history with Gitleaks and calls `make ci`. Keep the whitespace check in the [Makefile](Makefile) and add the project’s build and tests.

[Dependabot](.github/dependabot.yml) checks GitHub Actions weekly. Add the package ecosystems your project uses. In repositories set up with `new-repo`, only a PR with a single patch or minor update to shared CI qualifies for automatic merging after checks pass. Other updates need a manual merge.

GitHub inherits the security policy and issue and PR templates from [kettarry/.github](https://github.com/kettarry/.github) unless the project provides its own.
