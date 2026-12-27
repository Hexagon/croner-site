---
title: "Pattern"
description: "Croner's cron pattern syntax: seconds and year fields, L, W, #, + and ?, nicknames, daylight saving time, and the matching options in each language."
nav_order: 2
# Addresses of the old JSDoc site (before 2023), which other sites still link to
aliases:
  - "/CronPattern.html"
  - "/pattern.js.html"
---

# Pattern

---

All Croner implementations (JavaScript/TypeScript, Rust, Python, .NET and C++) use the same pattern syntax, described on this page. Croner is compliant with the [Open Cron Pattern Specification (OCPS)](https://github.com/open-source-cron/ocps) versions 1.0 through 1.4, with one documented deviation in the recommended DST handling (see below). The expressions are based on Vixie Cron with powerful extensions:

> [!NOTE]
> Options are named in the style of each language, for example `domAndDow` in JavaScript and `dom_and_dow` in Rust, Python and C++. .NET uses its own names, such as `RequireBothDayFields`. See [Options in each language](#options-in-each-language) below.

```
// ┌──────────────── (optional) second (0 - 59)
// │ ┌────────────── minute (0 - 59)
// │ │ ┌──────────── hour (0 - 23)
// │ │ │ ┌────────── day of month (1 - 31)
// │ │ │ │ ┌──────── month (1 - 12, JAN-DEC)
// │ │ │ │ │ ┌────── day of week (0 - 6, SUN-SAT)
// │ │ │ │ │ │       (0 to 6 are Sunday to Saturday; 7 is Sunday, the same as 0)
// │ │ │ │ │ │
// * * * * * *
```

*   **OCPS 1.2**: Optional second and year fields for enhanced precision:
	-   6-field format: `SECOND MINUTE HOUR DAY-OF-MONTH MONTH DAY-OF-WEEK`
	-   7-field format: `SECOND MINUTE HOUR DAY-OF-MONTH MONTH DAY-OF-WEEK YEAR`
	-   Supported year range: 1-9999 in JavaScript, Python and C++. Rust and .NET accept years up to 5000 in the pattern, but stop searching at the start of year 5000, so in practice runs go up to 4999
	-   Wildcard steps in the year field count from year 0, as OCPS 1.2 requires, so `*/2` matches even years and `*/4` leap years in every implementation. A year step larger than the year range is an error. Use a range for odd years: `1971-2199/2`. Before Rust 5.1.0 and .NET 1.2.0, `*/2` matched odd years there.

*   **OCPS 1.3**: Advanced calendar modifiers:
	-   *L*: Last day of month or last occurrence of a weekday. `L` in day-of-month = last day of month; `LW` = last weekday of the month; `5L`, `5#L` or `FRI#L` = last Friday of the month.
	-	*W*: Nearest weekday. `15W` triggers on the weekday closest to the 15th (moves to Friday if 15th is Saturday, Monday if 15th is Sunday). Won't cross month boundaries.
	-	*#*: Nth occurrence of a weekday. `5#2` = second Friday; `MON#1` = first Monday of the month.

*   **OCPS 1.4**: Enhanced logical control:
	-   *+*: Explicit AND logic modifier. Prefix the day-of-week field with `+` to require both day-of-month AND day-of-week to match. Example: `0 12 1 * +MON` only triggers when the 1st is also a Monday.
	-   *?*: Wildcard alias (behaves identically to `*`). **Non-portable**: Its use is discouraged in patterns intended for cross-system use. JavaScript, Python and C++ accept it in every field. Rust and .NET accept it only in day-of-month and day-of-week.
	-   DST handling, the same in every implementation and based on Vixie cron, which deviates from OCPS 1.4 §4.3.1 (see below):
		-   **Fixed-time jobs**, by default those with a single value in each of seconds, minutes and hours (e.g. `0 30 2 * * *`): A time that occurs twice (DST fall back) runs once, at the first occurrence. A time that doesn't exist (DST spring forward) runs at the first valid time after the gap. In JavaScript that has to be on the same day. In Rust, Python and .NET it is enough that the date matches the day, month and year fields, so when a gap ends at midnight the job can run at 00:00 the next day: `30 23 * * *` in `America/Nuuk` runs at 2024-03-31 00:00, while `30 23 30 * *` has no run in March 2024.
		-   **Interval jobs**, with a wildcard, step, range or list in seconds, minutes or hours (e.g. `*/5 * * * *` or `0 30 1,2 * * *`): A time that occurs twice runs on both occurrences, so the job keeps running through the repeated hour. A time that doesn't exist is skipped.
		-   Which jobs are fixed-time jobs differs from Vixie cron. Vixie cron treats a job as wild only when its minute or hour field starts with `*`, so a list or range (e.g. `30 2,14 * * *`) is a fixed-time job there, but an interval job in Croner by default. Every implementation has an option, `fixedTimeRule` (see [Options in each language](#options-in-each-language)), whose value `no-wildcard` makes every job without a wildcard (`*` or `?`) or step in seconds, minutes and hours a fixed-time job, closer to Vixie cron. Rust, Python and .NET also have `all`, which makes every job a fixed-time job, as in croner 2.x (in Rust since 5.0.2).
		-   Searches for next and previous runs move in real time. They never return a time they have passed, and cover the first pass through a repeated hour before the second.

> [!NOTE]
> **Deviation from OCPS 1.4:** OCPS 1.4 §4.3.1 recommends that every job skips times in a DST gap, and runs only once when a time occurs twice. The same section asks implementations to align with Vixie cron, which runs interval jobs on both occurrences and runs fixed-time jobs after a gap. All Croner implementations follow Vixie cron, so that they schedule the same. They are stricter than Vixie cron about which jobs are fixed-time jobs, see above.

*   The implementations that schedule jobs (JavaScript, Python, .NET and C++) can also run a function once, at a date. JavaScript and Python take a date object or an ISO 8601 formatted string instead of the pattern. C++ uses `croner::Cron::once()`, with a time point or an ISO 8601 string, and .NET a `CronJob` constructor that takes a `DateTimeOffset`. An ISO 8601 string without an offset is read as local time in the job's time zone.

*   By default, Croner uses OR logic for day-of-month and day-of-week (OCPS 1.0 compliant). Example: `0 20 1 * MON` triggers on the 1st of the month OR on Mondays. Use the `+` modifier (`0 20 1 * +MON`) or the `domAndDow` option for AND logic (OCPS 1.4 compliant). For more information, see issue [#53](https://github.com/Hexagon/croner/issues/53).

| Field        | Required | Allowed values | Allowed special characters | Remarks                               |
|--------------|----------|----------------|----------------------------|---------------------------------------|
| Seconds      | Optional | 0-59           | * , - / ?                  | OCPS 1.2: Optional, defaults to 0. `?` not in Rust and .NET |
| Minutes      | Yes      | 0-59           | * , - / ?                  | `?` not in Rust and .NET              |
| Hours        | Yes      | 0-23           | * , - / ?                  | `?` not in Rust and .NET              |
| Day of Month | Yes      | 1-31           | * , - / ? L W              | L = last day, W = nearest weekday, LW = last weekday |
| Month        | Yes      | 1-12 or JAN-DEC| * , - / ?                  | `?` not in Rust and .NET              |
| Day of Week  | Yes      | 0-7 or SUN-SAT | * , - / ? L # +            | 0 and 7 = Sunday (standard mode)<br>1-7 = Sunday-Saturday (Quartz mode with the `alternativeWeekdays` option)<br># = nth occurrence (e.g. MON#2)<br>+ = AND logic modifier (OCPS 1.4) |
| Year         | Optional | 1-9999         | * , - /                    | OCPS 1.2: Optional, defaults to *. See the year range above |

> [!NOTE]
> - Weekday and month names are case-insensitive. Both `MON` and `mon` work.
> - A weekday or month name has to stand alone: `SUN6`, `JANFEB` and `*/FRI` are errors, while `MON-FRI/2`, `JAN,FEB` and `FRI#2` work. `SUN-SUN` is Sunday only. In Rust, names have to stand alone since 5.0.2.
> - In JavaScript, Rust, Python and .NET, `L` and `LW` can be combined in a day-of-month list: `L,LW` runs on the last day and on the last weekday of the month (in Rust since 5.0.2). The same works in C++ since 0.4.0.
> - A wildcard can be one entry of a list, as OCPS 1.0 allows: `*,5 * * * *`. A day-of-month or day-of-week field whose first list entry is `*` is unrestricted (OCPS 1.0 §6.1), so `0 12 *,1 * MON` runs on Mondays only and `0 12 1 * *,MON` on the 1st only. `1,*` stays restricted. This holds in every implementation since Rust 5.0.2, Python 1.3.0, .NET 1.1.0 and C++ 0.4.0.
> - An empty field or list entry, such as `1,`, `1,,2` or a `+` with no weekday after it, is an error in every implementation (in Rust since 5.0.2).
> - With Quartz weekday numbering, a day-of-week range whose end is before its start wraps around the week: `SAT-SUN` is Saturday and Sunday, `FRI-MON` Friday to Monday (in C++ since 0.4.0).
> - When using `L` in the Day of Week field with a range, it affects all specified weekdays. For example, `5-6#L` means the last Friday and Saturday in the month.
> - The `#` character specifies the "nth" weekday of the month. For example, `5#2` = second Friday, `MON#1` = first Monday.
> - The `W` character operates within the current month and won't cross month boundaries. If the 1st is a Saturday, `1W` matches Monday the 3rd. `W` ends the entry: `15W5` is an error (in Rust since 5.1.0, which read it as `15W`).
> - A step must start and end inside its field: `1-60/10` is an error, use `1-59/10`. With `sloppyRanges`, a start outside the field such as `60/5` or year `0/2` is an error too, and `7/2` in day-of-week is Sunday only (since JavaScript 11.2.0, Python 1.4.0 and C++ 0.4.0).
> - The `+` modifier (OCPS 1.4) enforces AND logic: `0 12 1 * +MON` only runs when the 1st is also a Monday.
> - **Quartz mode**: Enable the `alternativeWeekdays` option to use Quartz-style weekday numbering (1=Sunday, 2=Monday, ..., 7=Saturday) instead of the standard format (0=Sunday, 1=Monday, ..., 6=Saturday). This is useful for compatibility with Quartz cron expressions.

**OCPS 1.1**: Predefined schedule nicknames are supported:

| Nickname | Description |
| -------- | ----------- |
| \@yearly / \@annually | Run once a year, i.e.  "0 0 1 1 *". |
| \@monthly | Run once a month, i.e. "0 0 1 * *". |
| \@weekly | Run once a week, i.e.  "0 0 * * 0". |
| \@daily / \@midnight | Run once a day, i.e.   "0 0 * * *". `@midnight` is supported in Rust since 5.1.0. |
| \@hourly | Run once an hour, i.e. "0 * * * *". |
| \@reboot | Recognized but not supported. Gives an error, as Croner cannot detect system reboot events. |

## Options in each language

The options that change how patterns are read have the same meaning in every implementation:

| JavaScript            | Rust                        | Python                 | .NET                  | C++                    |
|-----------------------|-----------------------------|------------------------|-----------------------|------------------------|
| `domAndDow`           | `dom_and_dow`               | `dom_and_dow`          | `RequireBothDayFields` | `dom_and_dow`          |
| `alternativeWeekdays` | `alternative_weekdays`      | `alternative_weekdays` | `QuartzWeekdays`      | `alternative_weekdays` |
| `sloppyRanges`        | `sloppy_ranges`             | `sloppy_ranges`        | `LenientSteps`        | `sloppy_ranges`        |
| `mode`                | `seconds`, `year`           | `mode`                 | `Seconds`, `Year`     | `mode`                 |
| `fixedTimeRule`       | `fixed_time_rule`           | `fixed_time_rule`      | `FixedTimeRule`       | `fixed_time_rule`      |

In Rust these are set on the `CronParser` builder, and in .NET on `CronParserOptions`. See the documentation of each implementation for all options: [JavaScript](/usage/configuration/), [Rust](https://github.com/Hexagon/croner-rust#configuration), [Python](https://github.com/Hexagon/croner-py#options), [.NET](https://github.com/Hexagon/croner-dotnet#evaluating-patterns-cron) and [C++](https://github.com/Hexagon/croner-cpp#options).
