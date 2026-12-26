---
title: "Installation"
description: "Install Croner for JavaScript/TypeScript (Node.js, Bun, Deno, browser), Rust, Python, .NET or C++: package names, commands and supported versions."
nav_order: 1
---

# Installation

---

Croner is available for JavaScript/TypeScript, Rust, Python, .NET and C++. Pick the section for your language.

## JavaScript / TypeScript

Croner can be installed using your preferred package manager or CDN. After installation, it can be included in your project as follows:

> [!NOTE]
> If you are migrating from a different library such as `cron` or `node-cron`, or upgrading from an older version of croner, see the [Migration Guide](/migration/).

### Importing with Node.js or Bun

For Node.js or Bun, install `croner` from npm (`npm install croner`), then use ESM Import or CommonJS Require:

```ts
// ESM Import
import { Cron } from "croner";

// or CommonJS Require, destructure to add type hints
const { Cron } = require("croner");
```

### Importing with Deno

For Deno, import Croner from JSR:

```ts
import { Cron } from "jsr:@hexagon/croner@11.2.1";
```

### In a Webpage Using the UMD-module

To use Croner in a webpage, you can load it as a UMD module from a CDN:

```html
<script src="https://cdn.jsdelivr.net/npm/croner@11/dist/croner.umd.js"></script>
```

## Rust

Croner for Rust needs Rust 1.85 or later. Add `croner` to your `Cargo.toml`:

```toml
[dependencies]
croner = "5.1"
```

`chrono` is the default date and time backend. To use `jiff` 1.0 instead, disable the default features and keep `std`:

```toml
[dependencies]
croner = { version = "5.1", default-features = false, features = ["std", "jiff"] }
jiff = "1"
```

Leave out `std` to use croner in `no_std` environments (an allocator is still required). Coming from 4.x, see [MIGRATION.md](https://github.com/Hexagon/croner-rust/blob/main/MIGRATION.md). See [croner-rust](https://github.com/Hexagon/croner-rust) for usage.

## Python

Croner for Python needs Python 3.9 or later:

```bash
pip install croner
```

On Windows, which has no system time zone database, use `pip install croner[tzdata]` to use the `timezone` option. See [croner-py](https://github.com/Hexagon/croner-py) for usage.

## .NET

Croner for .NET targets .NET 8 and .NET 10:

```sh
dotnet add package Croner
```

The current release is 1.2.3, see the [changelog](https://github.com/Hexagon/croner-dotnet/blob/main/CHANGELOG.md). Coming from a 1.0.0 preview, note that 1.0.0-preview.2 renamed several members of preview.1 (for example `IterAfter` is now `GetNextOccurrences`), and 1.0.0 parses patterns more strictly.

See [croner-dotnet](https://github.com/Hexagon/croner-dotnet) for usage.

## C++

Croner for C++ is header-only and needs C++17 and threads. Add it with CMake `FetchContent`:

```cmake
include(FetchContent)
FetchContent_Declare(croner
  GIT_REPOSITORY https://github.com/Hexagon/croner-cpp.git
  GIT_TAG        <tag or commit>)
FetchContent_MakeAvailable(croner)
target_link_libraries(my_app PRIVATE croner::croner)
```

It can also be installed with CMake (`find_package(croner)`) or a local Conan recipe, or by copying the headers in `include/croner` to your include path.

Time zones are read from the system zoneinfo database on Linux, macOS and the BSDs. On Windows, build as C++20 with MSVC to use `std::chrono::tzdb`. See [croner-cpp](https://github.com/Hexagon/croner-cpp) for details and usage.
