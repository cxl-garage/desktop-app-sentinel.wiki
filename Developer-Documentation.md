Sentinel Desktop is an offline Electron desktop app to run Conservation X Labs' images in a user's local computer. Sentinel Desktop works on Mac (Intel and Apple Silicon chips) and Windows.

#### Table of Contents

- [Stack](#stack)
- [Architecture](#architecture)
- [Local set up](#local-set-up)
- [Working with Prisma](#working-with-prisma)
  - [Data migrations](#data-migrations)
  - [Running Prisma commands within the desktop app](#running-prisma-commands-within-the-desktop-app)
- [Packaging the app](#packaging-the-app)
  - [Configuring code signing and notarization](#configuring-code-signing-and-notarization)
    - [MacOS: Code signing configuration](#macos-code-signing-configuration)
    - [MacOS: Notarization configuration](#macos-notarization-configuration)
    - [Windows: Code signing configuration](#windows-code-signing-configuration)
  - [Bundling prisma](#bundling-prisma)
    - [Upgrading Prisma binaries](#upgrading-prisma-binaries)

# Stack

- [Electron](https://www.electronjs.org/): JS framework to build cross-platform desktop app
- [TypeScript](https://www.typescriptlang.org/): For strongly typed JavaScript
- [React](https://react.dev/): Frontend library
- [Electron React Boilerplate](https://electron-react-boilerplate.js.org/): Electron boilerplate used to start a repo with Electron + React + Webpack + Electron-builder.
- [electron-builder](https://www.electron.build/index.html): Used to package and distribute Electron apps with "auto update."
- [Ant Design](https://ant.design/): UI Component Library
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

If the database schema ever needs to change, follow [Prisma's documentation](https://www.prisma.io/docs/orm/prisma-migrate/workflows/data-migration) on how to create new data migrations so that users do not suffer a loss of data when their local databases migrate. When a user starts the Sentinel Desktop app, we automatically run a database migration command.

> [!IMPORTANT]
> If you are pushing changes that require database migrations, **always** test your **production bundle** by generating a new package with `yarn package`, then running it and verifying that the database schema migrated **without any loss of data**. Never publish a new release if you haven't tested the bundled app that will be distributed in production.


## Running Prisma commands within the desktop app

The main obstacle with Prisma is that we are running it on a local desktop app and not a cloud-hosted web app. This means that instead of one centralized database (like in web apps) which can be migrated when a new version is deployed, each user has their own database stored locally. Theoretically, we would run Prisma's CLI to create or migrate databases when a user installs or upgrades an app, but there are no "after app install" hooks where we can trigger prisma commands.

Instead, we run prisma CLI commands at runtime to either create or migrate the database. An example of this can be seen at `src/main/main.ts` in the `setupApp()` function. You will find here a `runPrismaCommand` function call where we migrate the database.

# Packaging the app

**In short, `yarn package` is all you need to create an app bundle.**

This command will handle code signing for both MacOS and Windows and (optionally) notarization (which is only required for MacOS). By default, notarization will be skipped unless this is being packaged in CI (which has not currently been set up in this repo). This is because of how long the notarization process can take. Typically, `yarn package` is a command you will be running locally just to test a bundled app, so you will not need notarization. If you did need to notarize, then run `CI=true yarn package` to enable the `CI` environment variable. This will take longer, but will result in a notarized bundle for MacOS.

The bundled apps (for Mac Intel, Mac Apple Silicone, and Windows) can be found in `release/build`. As of Mac OS 10.15 all apps must be notarized in order to be distributed, but this will be covered in the later sections on how to release a new version.

Packaging is handled by [electron-builder](https://www.electron.build/) library. The bundling configuration can be found in `package.json` within the `"build"` object.

The following sections will cover the local configurations you need to set up to get `yarn package` working.

## Configuring code signing and notarization

> [!NOTE]
> Assuming code signing and notarization is already fully set up, you will only need to run `CI=true yarn package` to code sign, notarize, and produce app bundles for Mac Intel chip, Mac Apple Silicone chip, and Windows.

Code Signing is necessary to distribute apps so that they can be installed by users without warnings. This app supports both Mac and Windows, so you will need to obtain code signing certificates for both. For Mac, you can follow the Apple developer documentation to obtain a code signing certificate. You should obtain the "Developer ID Application" certificate (**not** the "Developer ID Installer" certificate). For Windows, there are several valid [code signing certificate authorities](https://learn.microsoft.com/en-us/windows-hardware/drivers/dashboard/code-signing-cert-manage) you can use. These docs assume you are using DigiCert.

The following instructions cover how to configure your local set up to code sign and notarize when when bundling the app locally.

### MacOS: Code signing configuration

You will need both a private key (typically either a `.p12` or a `.pem` file) and the certificate file (typically a `.cer` file).

**1. Create a combined `.p12` file that contains both the private key and certificate**

You should only need to do the following steps once.

1. If your private key is already in a `.p12` file, you will need to export it into a `.pem` file:

```
openssl pkcs12 -in PATH_TO_P12_FILE -nocerts -out YOUR_PRIVATE_KEY.pem
```

2. Once you have your private key in a `.pem` file, you will need to combine it with your certificate into a single `.p12` file:

```
openssl pkcs12 -export -inkey PATH_TO_PEM_FILE -in PATH_TO_CER_FILE -legacy -out YOUR_NEW_COMBINED_CERT.p12
```

3. Double click the new `.p12` file and enter the password chosen by your organization when the certificate was created. This will import the certificate and private key to your keychain.

**2. Point your .env to your certificate**

In your `.env` file, you will need the following three variables:

```
CSC_LINK="path/to/your/certificate.p12"
CSC_KEY_PASSWORD="your_password"
CSC_NAME="Certificate name from your keychain"
```

- `CSC_LINK` is an absolute path to the certificate on your local machine.
- `CSC_KEY_PASSWORD` is the certificate password your organization chose.
- You can find `CSC_NAME` in your keychain clicking on the certificate and looking at its Common Name. Exclude the prefix "Developer ID Application" from this string. The name will typically be of the form "Your Organization (1234ABCDEF)".

**3. Code sign the app**

1. Run `yarn package` to package the app

2. In `release/build/mac` and `release/build/mac-arm64` you should find bundled versions of the app (for Intel and Apple Silicone chips, respectively). The packaging process should have code signed the bundles automatically.

If you ever need to code sign an app manually during development (for example, if you are testing a new certificate), you can use:

```
codesign --verbose=4 -s "YOUR_CERTIFICATE_COMMON_NAME" --deep --force PATH_TO_SENTINEL_DESKTOP_APP.app
```

**4. Verify the app is code signed**

You can check an app's code signed status by running:

```
codesign --deep --verify --verbose=4 PATH_TO_YOUR_APP.app
```

A successfully code signed app should say something like `valid on disk` and that it `satisfies its Designated Requirement`

### MacOS: Notarization configuration

Notarization is only needed for Mac apps. Notarization occurs during the packaging process, after code signing, in the `.erb/scripts/notarize.js` script. If you are running packaging manually, you will need to run `CI=true yarn package` to enable notarization. This is because notarization only runs during CI by default because it is a time-consuming process.

If this is your first time setting up your environment for notarization, then you will need your Apple ID, your app-specific password (**not** your Apple account password), and your team id (which you can find in your Apple developer account). Then add these variables to your `.env` file at the root of the project:

```
APPLE_ID="yourname@yourdomain.com"
APPLE_APP_SPECIFIC_PASSWORD="abcd-efg-hijk-lmnop"
APPLE_TEAM_ID="12345ABCDEF"
```

The [`.env.sample`](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/.env.sample) file shows the variables you will need to support both codesigning (all variables with a `CSC_` prefix) and notarization (all variables with an `APPLE_` prefix). 

### Windows: Code signing configuration

> [!WARNING]
> This section is a work in progress and needs to be updated.

For Windows there are a few options for valid Certificate Authorities. We use [Digicert](https://www.digicert.com/).

> [!WARNING]
> Code signing for Windows is not yet working successfully. This section will outline what has currently been set up, but it is still a work in progress.

Digicert uses cloud-based signing. This means that Digicert manages your certificate's private key. At the time of signing, your certificate (which should be stored locally) is uploaded the cloud and Digicert fetches the private key and produces a valid electronic signature that can be used to sign the application. This is different from code signing for Mac, where you are expected to have both the certificate and private key bundled together in a `.p12` file.

To use Digicert's cloud-based signing, you will need to use Digicert's [Signing Manager Controller (SMCTL)](https://docs.digicert.com/es/digicert-keylocker/tools/signing-tools/smctl.html). Once this is downloaded and installed, you should have the `smctl` command available.

> [!NOTE]
> SMCTL is just a unix command and installation is different from other apps. Firstly, if you have issues opening the `.dmg` on a Mac, run `sudo spctl --master-disable` to disable your Mac's Gatekeeper settings just to open the dmg. Then, copy the unix app in the dmg to `/usr/local/bin`. Once you open a new terminal session you should be able to run `smctl`

**Configuring SMCTL**

SMCTL requires setting up environment variables to point to your Digicert certificate and account. You will need to configure the following variables in your `.bash_profile` or `.zshrc` (whichever your OS uses).

```
export SM_API_KEY="API KEY GENERATED FROM DIGICERT ONE"
export SM_HOST="https://clientauth.one.digicert.com"
export SM_CLIENT_CERT_FILE=/path/to/your/locally/saved/cert_file.crt
export SM_CLIENT_CERT_PASSWORD=""
export SM_KEYPAIR_NAME=""
```

Once this is configured, you can run `yarn package` to build the app. Unfortunately, as of right now you will see error messages when building the Windows app that signing failed.

**Debugging Windows Code Signing**

Currently the code signing is configured in two places. First, in `package.json` in the `"build"` section we have:

```
"win": {
  "target": [
    "nsis"
  ],
  "sign": "scripts/customWindowsSign.js"
},
```

And then in [`scripts/customWindowsSign.js`](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/scripts/customWindowsSign.js) we have the script that calls `smctl` to sign the app.

## Bundling Prisma

> [!NOTE]
> At the time of writing, Prisma is being bundled successfully with the app when packaging. This section is here just for completeness in case changes ever need to be done to how Prisma is bundled.

Prisma adds some difficulty to the bundling process because Prisma migrations need to occur at runtime. This means that the Prisma binaries need to be included in the app bundle. The main challenge here is ensuring that the appropriate OS-specific binary is included for its corresponding build (e.g. the Windows Prisma binaries needs to be included for the Windows build of Sentinel Desktop).

To do this there were 3 changes that were made to the build configuration:

1. Any Prisma files are excluded from the internal app bundle (this happens in package.json's `"build.files"`)
2. All Prisma files are added to the app bundle's external resources (this happens in package.json's `"build.extraResources`")
3. The appropriate Prisma binaries are copied from the `bin/` directory (at the root of the repo) to the appropriate directory in `node_modules`

### Upgrading Prisma binaries

Prisma binary versions should be kept in sync with the library version in `package.json`.

Prisma binaries in the `bin/` directory should be named with their corresponding version. At the time of writing, the binaries are version 5.2.0, which is consistent with the library version in `package.json`

If you need to upgrade binaries, you will need to find and download the newest Prisma binaries manually and commit them to the repo.

1. Find the commit hashes in the [prisma-engines](https://github.com/prisma/prisma-engines/tags) repository and choose the release you want. For each platform you will need to download the query engine and the schema engine.

2. Download them from: https://binaries.prisma.sh/all_commits/[commit_hash]/[platform]/[engine-name].gz

  The platform name can be `windows`, `darwin` (for Intel chip), or `darwin-arm64` (for Apple Silicone chip)

  The engine names are `libquery_engine.dylib.node` (for mac/darwin), `query_engine.dll.node` (for windows), or `schema-engine` (for either).

3. Once downloaded, copy and commit these to the `bin/` directory. Please follow the naming schema of the binaries already in there. Remember to update the version number.

4. Remove the previous binaries.

5. Run `yarn package` to generate the Windows and Mac installers.