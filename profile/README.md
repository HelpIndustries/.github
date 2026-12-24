![Help Industries Banner](../banner.png)

# Help Industries

Lightweight, zero-bloat C++ build tools, reflection libraries, and CLI utilities.

---

## Ecosystem Overview

### Build System & Package Manager

| Project | CLI | Description | Standard |
| :--- | :---: | :--- | :---: |
| **[HelpMake](https://github.com/HelpIndustries/HelpMake)** | `hm` | A lightweight language-agnostic Build system, mainly built for C/C++. Core features: simple syntax, auto-detection. | C++20 |
| **[Help_Hub](https://github.com/HelpIndustries/Help_Hub)** | `hhub` | A lightweight Package Manager for the Help_Industries. Use this to download and install any of these tools. | C++20 |

### Header-Only C++ Libraries

| Project | Namespace | Description | Standard |
| :--- | :---: | :--- | :---: |
| **[Help_Library](https://github.com/HelpIndustries/Help_Library)** | `hp` | General-purpose C++ library. Core features: metaprogramming, keywords, serializers, TUI, etc. | C++26 |
| **[Help_Serialize](https://github.com/HelpIndustries/Help_Serialize)** | `hp::ser` | JSON serializer built using C++26 reflection. Included in `Help_Library`. | C++26 |
| **[Help_CLI](https://github.com/HelpIndustries/Help_CLI)** | `hp` | CLI library. Maps commands, flag aliases, and nested subcommands. | C++20 |
| **[Help_Test](https://github.com/HelpIndustries/Help_Test)** | `hp` | Test suite library. Register tests and run them. | C++20 |

### CLI Developer Utilities

| Project | CLI | Description | Standard |
| :--- | :---: | :--- | :---: |
| **[Help_Temp](https://github.com/HelpIndustries/Help_Temp)** | `ht` | Project template generator. Generates base skeleton projects for C/C++, raylib, SFML, GLFW, zig, pawn, SDL, etc. | C++20 |
| **[Help_Bench](https://github.com/HelpIndustries/Help_Bench)** | `hbench` | Benchmark tool. Benchmark any command across multiple runs, load commands from a config file, and export results. | C++20 |
| **[Help_Snip](https://github.com/HelpIndustries/Help_Snip)** | `hsnip` | Snippet manager. Save daily use commands and reuse them without rewriting them. | C++20 |
| **[Help_Path](https://github.com/HelpIndustries/Help_Path)** | `hp` | System `PATH` tool. Saves any folder or executable directory directly to the system `PATH`. | C++17 |
| **[Help_Unix](https://github.com/HelpIndustries/Help_Unix)** | `hu` | Unix tool. Reproduces the job of `cat`, `grep`, `wordcount`, `head`, `tail`, `ls`, and `tree`. | C++20 |
| **[Help_Todo](https://github.com/HelpIndustries/Help_Todo)** | `htodo` | CLI task manager. | C++20 |


---

## Quick Start

Install the entire ecosystem via **[Help_Hub](https://github.com/HelpIndustries/Help_Hub)**:

```bash
hhub build all
```

---

## License

All projects under **Help Industries** are open-source under the **MIT License**.
