Sentinel Desktop is an offline Electron desktop app to run Conservation X Labs' images in a user's local computer. Sentinel Desktop works on Mac (Intel and Apple Silicon chips) and Windows.

#### Table of Contents

- [Stack](#stack)
- [Architecture](#architecture)
- [Local set up](#local-set-up)
- [Working with Prisma](#working-with-prisma)
  - [Data migrations](#data-migrations)
  - [Running Prisma commands within the desktop app](#running-prisma-commands-within-the-desktop-app)
  - [Browsing the production Prisma database for a packaged app](#browsing-the-production-prisma-database-for-a-packaged-app)
- [Packaging the app](#packaging-the-app)
  - [Configuring code signing and notarization](#configuring-code-signing-and-notarization)
    - [MacOS: Code signing configuration](#macos-code-signing-configuration)
    - [MacOS: Notarization configuration](#macos-notarization-configuration)
    - [Windows: Code signing configuration](#windows-code-signing-configuration)
  - [Bundling prisma](#bundling-prisma)
    - [Upgrading Prisma binaries](#upgrading-prisma-binaries)
- [Publishing new releases](#publishing-new-releases)
  - [Configuring app publishing](#configuring-app-publishing)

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

If the database schema ever needs to change, which you will know is the case because you updated `prisma/schema.prisma`, then run `yarn db-new-migration "Migration description"` to create a new migration script. **The migration description must go in quotation marks.**

This will generate a new database migration in the `prisma/migrations` directory, but it will **not** apply the migration to your database yet. Open the auto-generated SQL script that was generated in that directory and verify that it looks right, otherwise edit/fix it.

Run `yarn db-upgrade` to upgrade your database to the newest version. Then open your database and verify that the migration happened successfully **with no loss of data.** You should also check the `_prisma_migrations` table to verify that the last row is now the latest migration that was applied.

If you are pulling in the most recent changes to your repo and a migration is necessary, you only need to run `yarn db-upgrade`. You do not need to run `yarn db-new-migration` because you are not trying to create a **new** migration, you are simply trying to apply migrations that were already committed to the repo so that your local database can be in sync.

> [!IMPORTANT]
> If you are pushing changes that require database migrations, **always** test your **production bundle** by generating a new package with `yarn package`, then running it and verifying that the database schema migrated **without any loss of data**. Never publish a new release if you haven't tested the bundled app that will be distributed in production. If a user suffers any loss of data when they install a new version it cannot be rolled back and this can be a very poor user experience.

## Running Prisma commands within the desktop app

The main obstacle with Prisma is that we are running it on a local desktop app and not a cloud-hosted web app. This means that instead of one centralized database (like in web apps) which can be migrated when a new version is deployed, each user has their own database stored locally. Theoretically, we would run Prisma's CLI to create or migrate databases when a user installs or upgrades an app, but there are no "after app install" hooks where we can trigger prisma commands.

Instead, we run prisma CLI commands at runtime to migrate the database. This happens in `src/main/main.ts` in the `setupApp()` function. You will find here a `runPrismaCommand` function call where we migrate the database.

## Browsing the production Prisma database for a packaged app

The path where the sqlite database is created can be found in [`src/main/util.ts`](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/src/main/util.ts#L8) in the `DB_PATH` variable.

While developing locally, the sqlite database is in `prisma/dev.db`. If the app is packaged (i.e. bundled using `yarn package`) then we use `app.getPath('userData')` to choose the directory location of `sentinel.db`. This is an Electron variable used to represent a common location to store user-writable data. The exact value of this variable will differ based on operating system. In MacOS, the 'userData' path is in `~/Library/Application Support/<your app name>`. Here you will be able to find and open `sentinel.db`. You can either use the command line to open it (`sqlite3 sentinel.db`) or download a relational database browser, such as [Antares](https://github.com/antares-sql/antares) to explore the database.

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

```bash
openssl pkcs12 -in PATH_TO_P12_FILE -nocerts -out YOUR_PRIVATE_KEY.pem
```

2. Once you have your private key in a `.pem` file, you will need to combine it with your certificate into a single `.p12` file:

```bash
openssl pkcs12 -export -inkey PATH_TO_PEM_FILE -in PATH_TO_CER_FILE -legacy -out YOUR_NEW_COMBINED_CERT.p12
```

3. Double click the new `.p12` file and enter the password chosen by your organization when the certificate was created. This will import the certificate and private key to your keychain.

**2. Point your .env to your certificate**

In your `.env` file, you will need the following three variables:

```bash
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

```bash
codesign --verbose=4 -s "YOUR_CERTIFICATE_COMMON_NAME" --deep --force PATH_TO_SENTINEL_DESKTOP_APP.app
```

**4. Verify the app is code signed**

You can check an app's code signed status by running:

```bash
codesign --deep --verify --verbose=4 PATH_TO_YOUR_APP.app
```

A successfully code signed app should say something like `valid on disk` and that it `satisfies its Designated Requirement`

### MacOS: Notarization configuration

Notarization is only needed for Mac apps. Notarization occurs during the packaging process, after code signing, in the `.erb/scripts/notarize.js` script. If you are running packaging manually, you will need to run `CI=true yarn package` to enable notarization. This is because notarization only runs during CI by default because it is a time-consuming process.

If this is your first time setting up your environment for notarization, then you will need your Apple ID, your app-specific password (**not** your Apple account password), and your team id (which you can find in your Apple developer account). Then add these variables to your `.env` file at the root of the project:

```bash
APPLE_ID="yourname@yourdomain.com"
APPLE_APP_SPECIFIC_PASSWORD="abcd-efg-hijk-lmnop"
APPLE_TEAM_ID="12345ABCDEF"
```

The [`.env.sample`](https://github.com/cxl-garage/desktop-app-sentinel/blob/main/.env.sample) file shows the variables you will need to support both codesigning (all variables with a `CSC_` prefix) and notarization (all variables with an `APPLE_` prefix). 

### Windows: Code signing configuration

For Windows there are a few options for valid Certificate Authorities. We use [Digicert](https://www.digicert.com/).

Digicert uses cloud-based signing. This means that Digicert manages your certificate's private key. This is different from code signing for Mac, where you are expected to have both the certificate and private key bundled together in a `.p12` file.

**1. Installing SMCTL**

To use Digicert's cloud-based signing, you will need to use Digicert's [Signing Manager Controller (SMCTL)](https://docs.digicert.com/es/digicert-keylocker/tools/signing-tools/smctl.html). Once this is downloaded and installed, you should have the `smctl` command available in your terminal. You may find that the download is just a `smctl` unix executable file, in which case "installation" is as simple as copying the unix binary to `/usr/local/bin/` so that it can be found when you execute `smctl` in your terminal.

In your terminal, run `which smctl` to verify that the SMCTL command exists now.

**2. Configuring SMCTL**

SMCTL requires setting up environment variables to point to your Digicert certificate and account. You will need to configure the following variables in your `.bash_profile` or `.zshrc` (whichever your terminal uses). These variables do **not** go in the `.env` file we've been using at the root of our project.

```bash
# DigiCert client authentication certificate details
export SM_CLIENT_CERT_FILE=/path/to/your/locally/saved/Certificate_pkcs12.p12
export SM_CLIENT_CERT_PASSWORD="<password for client certificate>"
export SM_API_KEY="API KEY GENERATED FROM DIGICERT ONE"
export SM_HOST="https://clientauth.one.digicert.com"
```

Run `smctl healthcheck` to test the validity of your configuration. If you get something that says `Status: Connected` it means that your configuration is working.

**3. Set up a PKCS11 Properties file**

Follow the steps here: https://docs.digicert.com/fr/software-trust-manager/tools/cryptographic-libraries-and-frameworks/pkcs11-library.html

At the end of this you should have a PKCS11 library file (likely named `smpkcs11.dylib` by default) stored locally and you should have created a file named `pkcs11properties.cfg` which should be co-located with the library file.

Now, add another environment variable to your `.bash_profile` or `zshrc`:

```bash
export SM_PKCS11_PROPERTIES_FILE=/path/to/your/pkcs11properties.cfg
```

**4. Get the keypair name for your DigiCert certificate**

Run `smctl keypair list` to get the list of keypairs. Under the `ALIAS` column, copy the keypair you will use. Now, let's add one more environment variable to your `.bash_profile` or `zshrc`:

```bash
export SM_KEYPAIR_NAME="key_xxxxxxx"
```

**5. Install code signing dependencies**

We will install `jsign`, which is an SMCTL dependency for code signing, and then `osslsigncode` which lets you verify if a windows executable is code signed even if you're on a Mac.

```
brew install jsign
brew install osslsigncode
```

**6. Run the code signing!**

At this stage, you can just run `yarn package` to generate a new app bundle, which will also generate a new windows `.exe` file in the `release/build` directory. By default, packaging the app will attempt to code sign thanks to this section in our `package.json`:

```json
"win": {
  "target": [
    "nsis"
  ],
  "sign": "scripts/customWindowsSign.js"
},
```

If you ever need to make changes to the code signing script, then `scripts/custonWindowsSign.js` is what you'll want to edit.

If you already had a bundled `.exe` file and you wanted to manually code sign it, you can run smctl directly using:

```bash
smctl sign --input "path/to/Sentinel Desktop Setup.exe" --keypair-alias $SM_KEYPAIR_NAME --config-file $SM_PKCS11_PROPERTIES_FILE -vvv
```

**7. Verify that code signing worked**

You can verify that code signing worked by using the osslsigncode package.

```bash
osslsigncode verify -in "path/to/Sentinel Desktop Setup.exe"
```

A successfully code signed Windows executable will say something like this:

```
Signature CRL verification: ok
Signature verification: ok

Number of verified signatures: 1
Succeeded
```

If it did not codesign successfully, it will say something like this:

```
Current PE checksum   : 00000000
Calculated PE checksum: 09B12B55
Warning: invalid PE checksum
No signature found
Unable to extract existing signature
Failed
```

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

# Publishing new releases 

> [!NOTE]
> Publishing a new release will only work if you are an owner of this NPM package. If you are not, then this step is not relevant (or possible) for you. If you need permissions to publish new releases, contact the NPM owner of this package for permissions.

To publish a new release (assuming you have already configured your environment to allow publishing), follow these steps:

1. Bump up the version number in `release/app/package.json`
2. Make a new commit for the updated version number and push to `main`.
3. Run `yarn publish`
4. Enter the same version number as in step 1 when prompted.
5. Enter your npm login details when prompted.
6. Wait for the publish to complete.
7. As an annoying quirk, this process will also now bump the version number in the root `package.json`. Make one more commit just for this minor change and push it to `main` as well. Our bundled app requires the package.json in `release/app` to be correct (which is why you update this in step 1 before building), but the `electron-builder` tool that we use for publishing requires and manages the version number in the root `package.json`.

## Configuring app publishing

1. Create an [NPM account](https://www.npmjs.com/) if you don't already have one.
2. Ask a package owner to be added as a package owner on NPM.
3. Create a github personal access token (go to Settings > Developer Settings > Personal access tokens > Tokens (classic)) with `repo` permissions.
4. Add a new environment variable to your `.bash_profile` or `.zshrc` with this token

```bash
export GITHUB_TOKEN="<your personal github access token>"
```

Now you should be able to run `yarn publish`, authenticate with NPM, and push new releases automatically to github.

Any new releases will automatically generate their description using all commits since the last release. If you want a more user-friendly release description, you will need to manually edit it yourself in the release page in GitHub.