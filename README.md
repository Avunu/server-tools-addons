<!-- odoo-nix:begin header -->

<div align="center">

<img src="auto_backup_fs_storage/static/description/icon.svg" width="80" alt="">

# Avunu server tools addons

Scheduled Odoo database backups to S3 and other storage

[![CI](https://github.com/Avunu/server-tools-addons/actions/workflows/ci.yml/badge.svg?branch=18.0)](https://github.com/Avunu/server-tools-addons/actions/workflows/ci.yml)
[![License: AGPL-3](https://img.shields.io/badge/license-AGPL--3-blue)](LICENSE)
[![Odoo 18.0](https://img.shields.io/badge/Odoo-18.0-blue)](https://github.com/odoo/odoo/tree/18.0)
[![Documentation](https://img.shields.io/badge/docs-docs.avunu.net-blue)](https://docs.avunu.net/server-tools-addons/)

</div>

<!-- odoo-nix:end header -->

## Overview

This repository extends [OCA/server-tools](https://github.com/OCA/server-tools): it adds a backup method to its `auto_backup`.

<!-- odoo-nix:begin addons -->

## Addons

### [Auto Backup - FS Storage](auto_backup_fs_storage/README.md)

`auto_backup_fs_storage`

Adds an **FS Storage** method to OCA's `auto_backup`: scheduled database dumps are
written to any `fs.storage` (S3 and other fsspec protocols), with the same retention
(`days_to_keep`) as the built-in local and SFTP methods.

<!-- odoo-nix:end addons -->

<!-- odoo-nix:begin installation -->

## Installation

In a project built with [odoo-nix](https://github.com/Avunu/odoo-nix):

```sh
odoo module add Avunu/server-tools-addons 18.0-release
```

Anywhere else, clone the repository and add it to your `addons_path`:

```sh
git clone --branch 18.0-release https://github.com/Avunu/server-tools-addons.git
```

Each addon is also a zip and a wheel on the [releases page](https://github.com/Avunu/server-tools-addons/releases).

The addons build on others from [OCA/server-tools](https://github.com/OCA/server-tools) and [OCA/storage](https://github.com/OCA/storage). Each addon's `__manifest__.py` lists what it needs.

<!-- odoo-nix:end installation -->

<!-- odoo-nix:begin support -->

## Support

- Documentation: [docs.avunu.net/server-tools-addons/](https://docs.avunu.net/server-tools-addons/)
- Bug reports and questions: [GitHub issues](https://github.com/Avunu/server-tools-addons/issues)
- E-mail: <mail@avu.nu>

<!-- odoo-nix:end support -->

<!-- odoo-nix:begin development -->

## Development

```sh
direnv allow         # or: nix develop --no-pure-eval
devenv up            # PostgreSQL, Odoo and Mailpit
odoo db provision    # a database with every addon here installed
odoo test auto_backup_fs_storage
```

Pull requests go to `18.0`. The managed files, checks and release flow are described in the [standards documentation](https://docs.avunu.net/odoo-nix/docs/standards/).

<!-- odoo-nix:end development -->

<!-- odoo-nix:begin license -->

## License

AGPL-3, Copyright (c) Avunu LLC → [LICENSE](LICENSE)

<!-- odoo-nix:end license -->
