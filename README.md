[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/massiws/ddev-bearer/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/massiws/ddev-bearer/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/massiws/ddev-bearer)](https://github.com/massiws/ddev-bearer/commits)
[![release](https://img.shields.io/github/v/release/massiws/ddev-bearer)](https://github.com/massiws/ddev-bearer/releases/latest)

# DDEV Bearer

## Overview

[Bearer](https://github.com/bearer/bearer) CLI is a static application security testing (SAST) tool that scans your 
source code and analyzes your data flows to discover, filter and prioritize security and privacy risks.

This add-on integrates Bearer Scan Service into your [DDEV](https://ddev.com/) project.

Please refer to the [Bearer documentation](https://docs.bearer.com/reference/config/) for a complete list of configuration options.

## Installation

```bash
# Install the add-on
ddev add-on get massiws/ddev-bearer

# Generate default Bearer configuration settings
ddev restart && ddev bearer init
```

After installation, make sure to commit the `.ddev` directory and the `bearer.yml` file to version control.

## Usage

| Command                                | Description                                 |
|----------------------------------------|---------------------------------------------|
| `ddev bearer [path] [command] [flags]` | Scan project for security and privacy risks |
| `ddev logs -s bearer`                  | Check Bearer logs                           |

See Bearer documentation for a complete list of [commands](https://docs.bearer.com/reference/commands) and [flags](https://docs.bearer.com/reference/commands/#bearer%20init-flags).

## Advanced Customization

The `bearer.yml` file in the project folder contains the default configuration settings: edit as you like to customize 
Bearer behavior (see [docs](https://docs.bearer.com/reference/config/)). 

Restart DDEV after making changes.

## Credits

**Contributed and maintained by [@massiws](https://github.com/massiws)**
