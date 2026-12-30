# README starter

Copy the block below into the root `README.md`. Replace the text and `OWNER/REPO` links. Keep only links that work. Use the same structure for `README.ru.md`, with `[English](README.md) · **Русский**` in the first line of navigation.

```markdown
# Project name

![Project name and purpose](docs/media/banner.svg)

[![Latest release](https://img.shields.io/github/v/release/OWNER/REPO?display_name=tag&sort=date&style=flat)](https://github.com/OWNER/REPO/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/OWNER/REPO/ci.yml?branch=main&label=CI&style=flat)](https://github.com/OWNER/REPO/actions/workflows/ci.yml?query=branch%3Amain)
[![Code coverage](https://img.shields.io/codecov/c/github/OWNER/REPO/main?style=flat)](https://app.codecov.io/gh/OWNER/REPO/tree/main)
[![License](https://img.shields.io/github/license/OWNER/REPO?style=flat)](LICENSE)

**English** · [Русский](README.ru.md) | [Download](https://github.com/OWNER/REPO/releases/latest) · [Quick start](#quick-start) · [Guide](docs/guide.md) · [Report an issue](https://github.com/OWNER/REPO/issues/new/choose)

Describe a task the reader can finish and what they will see when it works.

**Supported platforms · Requirements**

[![What the screenshot shows](docs/media/preview.png)](docs/media/preview.png)

*Explain the result. Label any sample data and mention optional dependencies.*

## Quick start

1. Name the prerequisite and link to it.
2. Give the exact file or command to run. Put any warning before the risky step.
3. Describe the first visible result and where to look if it is missing.

[Settings](docs/guide.md) · [Build from source](BUILDING.md) · [License](LICENSE)
```

## Badges

Keep one compact row of linked badges directly below the banner, before navigation. Use the same images, order and destinations in both languages. Replace `OWNER/REPO` in the images **and** links. Keep only the badges that apply:

- **Release:** include it once the first stable release is public. Check that the tag matches `/releases/latest`. Until then, remove the Download link too.
- **CI:** use the workflow filename and default branch in both URLs. Omit CI if there is no workflow. Before its first run, link to the file instead: `[![CI: GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-0969da?style=flat)](.github/workflows/ci.yml)`.
- **Code coverage:** link to the public test coverage report for the default branch. The example uses Codecov. Replace `main` in both URLs or use your provider’s badge and report. Check that the percentage matches the report, including 0%. Never hard-code a value. If the badge says `unknown` or no report is public yet, omit it until the first measured result is available.
- **License:** link to the actual license file. If GitHub cannot identify the license, omit the badge. Remove the footer link if there is no file.

If none apply, put navigation directly below the banner. Recheck the row at the first stable release and whenever you update the README. Check the badge text as well as the links: an error can look like a valid image.

## Preview and checks

For a CLI, replace the screenshot with a short command and verified output. If a binary is available, link directly to the installer rather than a source archive. For a second example, use a small side-by-side comparison or link to a full-size view. Keep the primary action and requirements in text so they work without images.

Before publishing, open the rendered README in both languages. Follow each link, check the banner at phone width and remove personal data from screenshots. Review the repository description, topics and website link separately: GitHub does not copy them from this file.
