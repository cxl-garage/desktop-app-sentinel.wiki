Sentinel Desktop is an offline Electron desktop app to run Conservation X Labs' images in a user's local computer. Sentinel Desktop works on Mac (Intel and Apple Silicon chips) and Windows.

#### Table of Contents
- [Stack](#stack)
- [Architecture](#architecture)
- [Local set up](#local-set-up)
- [Working with Prisma](#working-with-prisma)
  - [Data migrations](#data-migrations)
- [Packaging the app](#packaging-the-app)
  - [Bundling prisma](#bundling-prisma)
  - [Running Prisma commands within the desktop app](#running-prisma-commands-within-the-desktop-app)
- [Code signing and notarization](#code-signing-and-notarization)

# Stack

- [Electron](https://www.electronjs.org/): JS framework to build cross-platform desktop app
- [TypeScript](https://www.typescriptlang.org/)
- [React](https://react.dev/)
- [Ant Design](https://ant.design/): UI Library
- [TailwindCSS](https://tailwindcss.com/): CSS Primitives
- [Prisma](https://www.prisma.io/): Database ORM to interact with a local SQLite database
- [SQLite](https://sqlite.org/): Lightweight database to store history of model executions locally
- [ESLint](https://eslint.org/): JavaScript/TypeScript linter
- [Prettier](https://prettier.io/): Code formatter
- [Docker Desktop](https://www.docker.com/products/docker-desktop/): Used to execute models. This is not used during development, but is a requirement at runtime. Installing Docker Desktop is a prerequisite to running the Sentinel Desktop app.
- [TensorFlow Serving](https://www.tensorflow.org/tfx/guide/serving): A serving system for machine learning models. This will run via Docker Desktop. This is not used during development, but is a requirement at runtime. It can be installed via the Sentinel Desktop app once you start up the app.

# Architecture

TBD

# Local set up

Follow the instructions in the [Readme](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/README.md) to set things up locally.

# Working with Prisma

Sentinel Desktop ships Prisma to interact with a local SQLite database that will get automatically created in the user's hard disk. Prisma is well documented and has tight integration to TypeScript.

Usually, other than `yarn make-db` (which you should have run as part of local set up), you won't need to run any prisma-specific commands. The exception is if you need to make changes to the database schema. You will need to [generate data migration scripts](https://www.prisma.io/docs/orm/prisma-migrate/workflows/data-migration).

## Data migrations

## Running Prisma commands within the desktop app

The main obstacle with Prisma is that we are running it on a local desktop app and not a cloud-hosted web app. This means that instead of one centralized database (like in web apps) which can be migrated when a new version is deployed, each user has their own database stored locally. Theoretically, we would run Prisma's CLI to create or migrate databases when a user installs or upgrades an app, but there are no "after app install" hooks where we can trigger prisma commands.

Instead, we run prisma CLI commands at runtime to either create or migrate the database. An example of this can be seen at `src/main/main.ts` in the `setupApp()` function. You will find here a `runPrismaCommand` function call where we migrate the database.

# Packaging the app

TBD

## Bundling prisma

TBD

# Code signing and notarization

TBD