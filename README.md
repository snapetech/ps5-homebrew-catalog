# PS5 Homebrew Catalog

[![CI](https://github.com/darkxex/ps5-homebrew-catalog/actions/workflows/ci.yml/badge.svg)](https://github.com/darkxex/ps5-homebrew-catalog/actions/workflows/ci.yml)
[![Catalog health](https://github.com/darkxex/ps5-homebrew-catalog/actions/workflows/health.yml/badge.svg)](https://github.com/darkxex/ps5-homebrew-catalog/actions/workflows/health.yml)

A community-maintained index of **native PS5 homebrew apps**. Each app is one
small JSON record that points to a release file its developer hosts in their
own GitHub Releases. This repository stores no binaries.

> [!IMPORTANT]
> **This catalog is an aggregator.** It lists apps; it doesn't build, maintain
> or support them. Each app belongs to its own developer. For a bug, a question
> or a feature request about an app, go to that app's GitHub repository (the
> **Source code** link on its page at [prosperostore.net](https://prosperostore.net/),
> or `source_repo` in its record) and contact its developer there. Issues here
> are for the catalog itself: a wrong or broken listing, the website or the
> store API.

**Native apps only.** Every listing is an application built for the PS5 that
installs as a title with its own title ID (`eboot.bin` and `sce_sys/`). ELF
payloads, PS4 packages, backports, emulator ROMs and web pages aren't listed.

The records here are the source of the [PS5 homebrew website](https://prosperostore.net/)
and of the store API that [ProsperoStore](https://github.com/darkxex/ProsperoStore)
reads to install listed apps on the console.

[Browse records](apps/) · [Submit an app](guides/listings-and-review.md#add-your-app) · [Trust and safety](guides/listings-and-review.md#trust-and-safety) · [API](guides/website-and-api.md#store-api) · [Credits](guides/maintenance-and-credits.md#credits) · [All guides](guides/README.md)

## List an application

1. Read the [review policy](docs/review-policy.md) and check whether the app already has a [record](apps/). Use the existing identity for an update.
2. Prepare the [metadata](docs/metadata.md), check [supported artifacts](docs/artifact-formats.md) and point to a release under the developer’s control.
3. Follow the [submission guide](docs/submitting.md) and run the [local checks](guides/maintenance-and-credits.md#run-the-checks-locally). Verify the download and release notes against the same version.

## Maintain an existing listing

| Task | Reference |
| --- | --- |
| Keep identifiers distinct | [Reserve a title ID](guides/listings-and-review.md#reserve-a-title-id) |
| Describe an update | [Versioning](docs/versioning.md) and [release notes](guides/listings-and-review.md#write-release-notes) |
| Diagnose a failed check | [Review checks](guides/listings-and-review.md#what-gets-checked) and [automation](docs/automation.md) |
| Integrate with the catalog | [Store API](docs/api.md) and [website](docs/website.md) |

A listing points to a developer’s release. Check its source and version before installing. The upstream website, issue links and status badges refer to the upstream catalog.

## Guides

<a id="add-your-app"></a><a id="how-it-works"></a><a id="record-format"></a><a id="reserve-a-title-id"></a><a id="trust-and-safety"></a><a id="what-gets-checked"></a><a id="write-release-notes"></a>

**[Listings and review](guides/listings-and-review.md)**

<a id="comments-and-likes"></a><a id="store-api"></a><a id="website"></a>

**[Website and API](guides/website-and-api.md)**

<a id="ai-assistance"></a><a id="credits"></a><a id="disclaimer"></a><a id="disclaimer-1"></a><a id="license"></a><a id="repository-layout"></a><a id="run-the-checks-locally"></a>

**[Maintenance and credits](guides/maintenance-and-credits.md)**

[Report a security issue](SECURITY.md) · [Contribute](CONTRIBUTING.md) · [License](LICENSE) · [Issues](https://github.com/snapetech/ps5-homebrew-catalog/issues)
