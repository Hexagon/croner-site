---
title: "Contributing"
description: "How to contribute to Croner: the repositories for JavaScript, Rust, Python, .NET and C++, where to report issues, and how to change and build this site."
nav_order: 4
# Addresses of the old JSDoc site (before 2023), which other sites still link to
aliases:
  - "/tutorial-CONTRIBUTING.html"
---

# Contributing to Croner

---

Croner is developed in one repository per language, plus one for this site. Contributions are welcome in all of them.

| Repository                                                | Contents                     | How to contribute                                                                         |
|-----------------------------------------------------------|------------------------------|-------------------------------------------------------------------------------------------|
| [croner](https://github.com/Hexagon/croner)               | JavaScript / TypeScript      | [CONTRIBUTING.md](https://github.com/Hexagon/croner/blob/master/CONTRIBUTING.md)          |
| [croner-rust](https://github.com/Hexagon/croner-rust)     | Rust                         | [Development](https://github.com/Hexagon/croner-rust#development)                         |
| [croner-py](https://github.com/Hexagon/croner-py)         | Python                       | [Development](https://github.com/Hexagon/croner-py#development)                           |
| [croner-dotnet](https://github.com/Hexagon/croner-dotnet) | .NET                         | [Development](https://github.com/Hexagon/croner-dotnet#development)                       |
| [croner-cpp](https://github.com/Hexagon/croner-cpp)       | C++                          | [Tests](https://github.com/Hexagon/croner-cpp#tests)                                      |
| [croner-site](https://github.com/Hexagon/croner-site)     | This site                    | See below                                                                                 |

If you're looking to support Croner financially, consider checking out our [Sponsorship page](/sponsors/).

## Issues

If you spot a problem, search the issues of the repository for that language first. Problems with the pattern syntax or DST handling often affect every implementation, so mention if you have checked the others.

A change to how patterns are read should be made in every implementation, so that a pattern gives the same runs in all languages. Open an issue in [croner](https://github.com/Hexagon/croner/issues) to discuss it first.

## Changing this site

The site is built from Markdown with [ombryt](https://ombryt.56k.guru), and published to GitHub Pages from the `main` branch of [croner-site](https://github.com/Hexagon/croner-site).

All pages are in `src/` in croner-site, and the site is built from that repository alone.

-   The overview, installation, pattern, contributing and sponsorship pages are shared by all implementations.
-   The usage, comparison and migration pages are for JavaScript.
-   The site follows the implementation repositories: `scripts/upstream.sh` lists what has changed in them since the site was last synced.

To build the site locally, install [ombryt](https://ombryt.56k.guru), then run `ombryt serve` in croner-site.
