[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/massiws/ddev-bearer/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/massiws/ddev-bearer/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/massiws/ddev-bearer)](https://github.com/massiws/ddev-bearer/commits)
[![release](https://img.shields.io/github/v/release/massiws/ddev-bearer)](https://github.com/massiws/ddev-bearer/releases/latest)

# DDEV Bearer

## Overview

This add-on integrates Bearer into your [DDEV](https://ddev.com/) project.

## Installation

```bash
ddev add-on get massiws/ddev-bearer
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev describe` | View service status and used ports for Bearer |
| `ddev logs -s bearer` | Check Bearer logs |

## Advanced Customization

To change the Docker image:

```bash
ddev dotenv set .ddev/.env.bearer --bearer-docker-image="ddev/ddev-utilities:latest"
ddev add-on get massiws/ddev-bearer
ddev restart
```

Make sure to commit the `.ddev/.env.bearer` file to version control.

All customization options (use with caution):

| Variable | Flag | Default |
| -------- | ---- | ------- |
| `BEARER_DOCKER_IMAGE` | `--bearer-docker-image` | `ddev/ddev-utilities:latest` |

## Credits

**Contributed and maintained by [@massiws](https://github.com/massiws)**
