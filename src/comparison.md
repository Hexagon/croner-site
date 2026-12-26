---
title: "Comparison (JavaScript)"
description: "How Croner for JavaScript compares with cron, node-cron, node-schedule and cronosjs: runtimes, dependencies, scheduling features and pattern syntax."
nav_title: Comparison
parent: Usage (JavaScript)
nav_order: 4
---

# Feature comparison

---

This page compares Croner for JavaScript with four other cron libraries on npm: cron, node-cron, node-schedule and
cronosjs. The versions compared are croner 11.2.1, cron 5.0.1, node-cron 4.6.2, node-schedule 2.1.2 and cronosjs 1.7.1.
The pattern rows were checked by running each library, and the other rows come from each library's types and
documentation (December 2026).

## Packages

|                                     | croner                       | cron      | node-cron | node-schedule              | cronosjs         |
|-------------------------------------|:----------------------------:|:---------:|:---------:|:--------------------------:|:----------------:|
| Weekly downloads (npm)\*            | 17.9M                        | 10.2M     | 7.3M      | 4.2M                       | 80K              |
| Dependencies                        | 0                            | 1 (luxon) | 0         | 3                          | 0                |
| TypeScript types included           | ✓                            | ✓         | ✓         | `@types/node-schedule`     | ✓                |
| Runtimes in the documentation       | Node.js, Deno, Bun, browsers | Node.js   | Node.js   | Node.js                    | Node.js, browsers |

\* npm downloads for 18 to 24 December 2026.

## Scheduling

|                                     | croner              | cron                | node-cron       | node-schedule   | cronosjs |
|-------------------------------------|:-------------------:|:-------------------:|:---------------:|:---------------:|:--------:|
| Time zones                          | ✓                   | ✓                   | ✓               | ✓               | ✓        |
| Overrun protection                  | `protect`           | `waitForCompletion` | `noOverlap`     |                 |          |
| Error handling                      | `catch`             | `errorHandler`      | `execution:failed` event | `error` event |  |
| Unref timers (optional)             | `unref`             | `unrefTimeout`      | `unref()`       |                 |          |
| Next run                            | ✓                   | ✓                   | ✓               | ✓               | ✓        |
| Next n runs                         | ✓                   | ✓                   | ✓               |                 | ✓        |
| Previous runs                       | ✓                   |                     |                 |                 |          |
| Check if a date matches             | ✓                   |                     | ✓               |                 |          |
| Minimum interval between runs       | ✓                   |                     |                 |                 |          |

## Pattern syntax

|                                     | croner              | cron      | node-cron | node-schedule | cronosjs |
|-------------------------------------|:-------------------:|:---------:|:---------:|:-------------:|:--------:|
| Seconds field                       | ✓                   | ✓         | ✓         | ✓             | ✓        |
| Year field                          | ✓                   |           |           |               | ✓        |
| Last day of month (`L`)             | ✓                   |           | ✓         | ✓             | ✓        |
| Last weekday of month (`5L`)        | ✓ (also `5#L`)      |           | ✓         | ✓             | ✓        |
| Nth weekday of month (`5#2`)        | ✓                   |           | ✓         | ✓             | ✓        |
| Nearest weekday (`15W`, `LW`)       | ✓                   |           | ✓         |               | ✓        |
| `?` as an alias for `*`             | ✓                   |           | ✓         | ✓             | ✓        |
| Day of month and day of week*       | OR, AND with `+` or `domAndDow` | OR | AND | OR       | OR       |

\* With both fields set, as in `0 0 13 * FRI`: OR runs on the 13th and on every Friday, AND only on Friday the 13th.
Standard cron (Vixie cron) and [OCPS](https://github.com/open-source-cron/ocps) use OR. Croner's `+` modifier
(`0 0 13 * +FRI`) or the option `domAndDow: true` gives AND.

> [!NOTE]
> All five libraries reject out-of-range values such as `0 0 32 * *` and `1-60/10 * * * *`. cronosjs has had no
> release since 2022.

See [Migration](/migration/) for how to move from cron or node-cron to Croner.
