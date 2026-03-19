# drupal7-custom-module-lab

A public learning repository to practice real Drupal 7 custom module fundamentals on a local Docker-based environment.

## Goal

This repository focuses on the first real customization layer in Drupal 7 through a custom module.

The lab demonstrates:

- how to place and structure a custom Drupal 7 module
- how to define admin routes with `hook_menu()`
- how to create custom admin pages
- how to build forms with Drupal 7 Form API
- how to persist simple values with `variable_set()`
- how to define a custom database table with `hook_schema()`
- how to store and read records with Drupal 7 Database API

## Stack

- Docker Desktop
- WSL 2
- Docker Compose
- Apache
- PHP 7.4
- MySQL 5.7
- Adminer
- Drupal 7.103

## Services

- App: `http://localhost:8080`
- Adminer: `http://localhost:8081`

## Database credentials

- Database: `drupal7`
- Username: `drupal`
- Password: `drupal`
- Host: `mysql`
- Port: `3306`

## Repository Structure

```text
drupal7-custom-module-lab/
├─ web/
│  └─ sites/
│     └─ all/
│        └─ modules/
│           ├─ contrib/
│           │  └─ admin_menu/
│           └─ custom/
│              └─ sc_custom_lab/
│                 ├─ sc_custom_lab.info
│                 ├─ sc_custom_lab.install
│                 └─ sc_custom_lab.module
├─ docker/
│  ├─ apache-php/
│  │  ├─ Dockerfile
│  │  └─ servername.conf
│  └─ php/
│     └─ drupal.ini
├─ scripts/
│  ├─ bootstrap.sh
│  ├─ reset-db.sh
│  └─ fix-permissions.sh
├─ .dockerignore
├─ .env.example
├─ .gitignore
├─ compose.yaml
├─ Makefile
└─ README.md
```

## Core, Contrib, and Custom

### Core
Drupal core is the code shipped with Drupal itself.

Examples:
- `modules/`
- `includes/`
- `misc/`
- `themes/`

### Contrib
Contrib modules are downloaded from Drupal.org and added to the project.

In this lab, contrib code lives in:

```text
web/sites/all/modules/contrib
```

Example:
- `admin_menu`

### Custom
Custom modules are written specifically for the project.

In this lab, custom code lives in:

```text
web/sites/all/modules/custom
```

Example:
- `sc_custom_lab`

## What the custom module includes

The `sc_custom_lab` module demonstrates:

- a custom admin menu entry
- a custom overview page
- a settings form using Drupal 7 Form API
- simple value persistence with Drupal variables
- a custom storage page
- a custom database table defined through `hook_schema()`
- record insertion and reading through Drupal Database API

## Routes provided by the module

- `admin/config/sc-custom-lab`
- `admin/config/sc-custom-lab/settings`
- `admin/config/sc-custom-lab/storage`

## Local Setup

### 1. Create the local environment file

```bash
cp .env.example .env
```

### 2. Bootstrap the project

```bash
make bootstrap
```

### 3. Open Drupal

```text
http://localhost:8080
```

### 4. Open Adminer

```text
http://localhost:8081
```

## Useful Commands

### Start the stack
```bash
make up
```

### Stop the stack
```bash
make down
```

### Restart services
```bash
make restart
```

### Rebuild and reset the database
```bash
make reset-db
```

### Fix Drupal runtime permissions
```bash
make fix-permissions
```

### Show service status
```bash
make ps
```

### Show logs
```bash
make logs
make logs-app
make logs-mysql
make logs-adminer
```

### Open container shells
```bash
make shell-app
make shell-mysql
```

### Show Drupal tables
```bash
make db-tables
```

### Show records from the custom table
```bash
make db-custom-table
```

## Drupal 7 concepts covered in this lab

### `hook_menu()`
Used to register admin paths and page callbacks.

### Form API
Used to build custom forms with:
- form builder functions
- validate handlers
- submit handlers

### Variable storage
Used for simple persistent values with:
- `variable_get()`
- `variable_set()`

### Database API
Used for custom data persistence with:
- `hook_schema()`
- `db_insert()`
- `db_select()`

## Runtime notes

- `web/sites/default/settings.php` is local runtime configuration and is ignored by Git
- `web/sites/default/files/` is runtime storage and is ignored by Git
- use `make fix-permissions` if Drupal local permissions become inconsistent
- use `make reset-db` if you want a clean reinstall

## What I learned in this repository

- how to distinguish core, contrib, and custom code in Drupal 7
- how to structure a Drupal 7 custom module
- how to define admin routes with `hook_menu()`
- how to create custom admin pages
- how to build forms with Drupal 7 Form API
- how to store simple settings with Drupal variables
- how to define and use a custom table with Drupal Database API
- how to verify custom module data directly in MySQL

## Disclaimer

Drupal 7 is a legacy platform.
This repository is intended for local learning and legacy maintenance practice, not as a production-ready template.
