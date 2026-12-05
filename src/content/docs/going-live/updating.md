---
title: "Updating Manablox"
description: "Move your CMS to a newer Manablox version: back up, change the versions, rebuild, and bring the database up to date."
---

New Manablox versions bring fixes, security updates and new features. Updating is the same few steps every time: make a backup, raise the version numbers in `package.json`, rebuild, start. The CMS itself never changes the database tables: in a `docker` project the `migrate` service updates them before the CMS starts, and in a `local` project you run `pnpm migrate`.

## How versions work

Your CMS is made of five `@manablox/*` packages, listed in `package.json`:

```json
"dependencies": {
  "@manablox/admin": "^0.50.0",
  "@manablox/cli": "^0.50.0",
  "@manablox/core": "^0.50.0",
  "@manablox/fields": "^0.50.0",
  "@manablox/server": "^0.50.0"
}
```

Each feature you picked adds its plugin: `@manablox/plugin-website` for designed websites, `@manablox/plugin-ai` for AI, `@manablox/plugin-workflows` for workflows and `@manablox/plugin-webhooks` for webhooks.

They are released together, always with the same version number. Keep them all on the same version: update them together, never one alone.

`package.json` holds a version range (the `^` means "this version or a compatible newer one"). The exact versions that get installed are recorded in `pnpm-lock.yaml`. That is why the lockfile has to be written again after every change.

To see the newest version, look up `@manablox/cli` on npmjs.com, or ask npm from the server (this runs npm in a temporary Node.js container, so it needs only Docker):

```sh
docker run --rm node:24-bookworm-slim npm view @manablox/cli version
```

## Before you update

Read what changed between your version and the new one in the [changelog](https://github.com/manablox/manablox-cms/blob/main/CHANGELOG.md), especially changes that need you to do something. While Manablox is in the `0.x` versions, a change in the second number (for example from `0.50` to `0.51`) can include such changes. Two of them come up often and have their own sections below: [new settings](#new-settings-and-files) and [encrypting stored secrets again](#encrypting-stored-secrets-again).

Let space imports that are still running finish first, and resume or delete imports that stopped partway: an import started on the old version may not resume on the new one (see [Moving a space](../admin/transfer.md#if-the-import-stops-partway)).

Then make a backup, so you can go back if something goes wrong:

```sh
./scripts/backup.sh
```

Also keep a copy of the two files you are about to change:

```sh
cp package.json package.json.before-update
cp pnpm-lock.yaml pnpm-lock.yaml.before-update
```

See [Backups](./backups.md) for what the backup contains.

## Update a docker project

Run these steps in your project folder on the server.

1. Open `package.json` (for example with `nano package.json`) and change the version of every `@manablox/*` package to the new one, for example from `^0.50.0` to `^0.51.0`. Leave `typescript` and `@types/node` as they are. Add the [new settings](#new-settings-and-files) the changelog names to `.env` and your config files now as well.
2. Write the lockfile again. The script runs pnpm in a temporary container:

```sh
./scripts/lockfile.sh
```

3. Build the new image:

```sh
docker compose build
```

4. If the changelog asks you to encrypt the stored secrets again, do it now, before the new version starts: see [Encrypting stored secrets again](#encrypting-stored-secrets-again). Then start it:

```sh
docker compose up -d
```

5. Watch the logs until the admin is back:

```sh
docker compose logs -f migrate api
```

Compose runs the `migrate` service first. It brings the database tables up to date for the new version and then stops. Only when it has finished successfully do `api` and `public` start again. So a migration problem stops the update before any visitor sees a half-updated CMS.

You should see `migrate` finish and `api` start. `docker compose ps` should show `api` as `(healthy)` again after about half a minute. Open the admin and check that you can sign in and see your content.

If you keep the project in Git, commit the new `package.json`, `pnpm-lock.yaml` and `pnpm-workspace.yaml` (pnpm may add a list of new packages to it while writing the lockfile).

:::tip
If you develop the project on your computer as well, run `pnpm install` and then `pnpm typecheck` there after changing the versions. It checks that your config files still fit the new version before you build on the server.
:::

## Update a local project

On your computer, with a project made with the `local` preset:

1. Change every `@manablox/*` version in `package.json`, as above.
2. Install them:

```sh
pnpm install
```

3. Stop `pnpm dev` with Ctrl+C if it is running, and update the database:

```sh
pnpm migrate
```

4. If the changelog asks for it, encrypt the stored secrets again with `pnpm exec manablox secrets rotate` (see [below](#encrypting-stored-secrets-again)).
5. Start `pnpm dev` again.

Instead of editing `package.json` by hand you can let pnpm do it. This moves every `@manablox/*` package to the newest version and updates `package.json` and the lockfile:

```sh
pnpm update "@manablox/*" --latest
```

Run `pnpm migrate` afterwards in any case.

## New settings and files

An update replaces the `@manablox/*` packages, not your project's own files: `.env`, `compose.yml` and the config files stay as `manablox create` wrote them. When the changelog names a new variable for `.env` or a new line for a config file, add it yourself before the new version starts. A production CMS that misses a secret it needs does not start, and its log names the variable.

The easiest way to see what a project of the new version looks like is to create one next to yours (run this in the folder that holds your project), with the same answers you gave for your own, and compare the files. Name the version you update to after `@manablox/cli@`; without it pnpm may pick the previous release, since it holds back versions published within the last day:

```sh
pnpm dlx @manablox/cli@0.53.0 create compare-me --no-install --no-git
```

Compare `.env`, `compose.yml`, `package.json` and the `manablox.*.ts` files with yours and copy over what is missing. Keep your own secrets and passwords; a secret that your `.env` does not have yet can come from the new project's `.env`, since it was generated at random. Delete the `compare-me` folder afterwards.

## Encrypting stored secrets again

The CMS keeps a few secrets in the database: the credentials of workflows and webhooks, the client secrets and keys of single sign-on providers, and the keys of AI providers. They are encrypted with `SECRETS_KEY`. A stored value that is not encrypted with it cannot be read: the admin then says "Stored keys and credentials are not readable until the operator runs manablox secrets rotate.", and every start of the CMS logs how many values are waiting.

`manablox secrets rotate` encrypts such values again with `SECRETS_KEY`. Run it once when the changelog says so, with the new version and its `.env`, after the old version stopped and before the new one starts: the old version cannot read the values any more once they are encrypted again.

In a docker project, after `docker compose build`:

```sh
docker compose stop api
docker compose run --rm api secrets rotate
docker compose up -d
```

In a local project, after `pnpm install` and `pnpm migrate`, with `pnpm dev` stopped:

```sh
pnpm exec manablox secrets rotate
```

It prints a line for each kind of secret and ends with `manablox: rotated 12 stored secrets` (the number of values it encrypted), or `manablox: nothing to rotate`. Values it encrypted already are skipped, so it does no harm to run it twice. It also moves secrets that a **Call an API** step of a workflow kept in its own settings into new credentials, named after the workflow and the step: a signing secret into the step's **Signing secret**, secret headers into its **Request headers** (see [Workflows](../admin/workflows.md#secrets-of-a-call-an-api-step)). It does so in the workflow's draft, in every saved version and in test runs, so nothing is left waiting afterwards.

It reads the stored values with `AUTH_SECRET`. If you replace `AUTH_SECRET` in the same update, put the old value into `.env` as `ROTATE_FROM_AUTH_SECRET` for this one run, and remove the line afterwards. With the wrong old secret the command stops before it changes anything, with `the stored values do not open with that secret`.

:::caution
A new `AUTH_SECRET` signs everyone out, and it ends two-factor sign-in for every account that uses it: the authenticator codes and the backup codes are encrypted with `AUTH_SECRET`, and `manablox secrets rotate` does not encrypt them again. Such an account cannot sign in afterwards. So before the update, ask everyone who uses two-factor authentication to [turn it off](../admin/two-factor.md#turning-it-off) and to set it up again after the update. If your installation requires it, set **Settings > Security** to **Optional** for that time, or nobody gets the **Turn off** button. For an account that was missed, your developer can turn it off in the database, as the [developer documentation](https://dev.manablox.io/deployment/security/#secrets) explains.
:::

## Your website

Your website is a separate project. If it uses `@manablox` packages (for example `@manablox/public-sdk`), update them there the same way, then build and deploy the website again.

## If something goes wrong

First look at the logs:

```sh
docker compose logs migrate api
```

If `migrate` failed, `api` does not start, and the message in the `migrate` log says why. [Common problems](../help/troubleshooting.md) covers the usual causes.

If you cannot fix it and need to go back to the old version:

1. Put the old files back:

```sh
cp package.json.before-update package.json
cp pnpm-lock.yaml.before-update pnpm-lock.yaml
```

2. Build the old image again:

```sh
docker compose build
```

3. Restore the backup you made before the update (use the folder name `backup.sh` printed):

```sh
./scripts/restore.sh backups/2026-09-11_03-00-00
```

The restore is needed because database updates only go forward: there is no command that undoes them, so the backup is your way back to the old database. The restore puts the database and the uploads back to the moment of the backup, then starts the CMS again with the old version.

:::caution
Anything editors changed between the backup and the restore is lost. Update at a quiet time, and ask editors to wait until you are done.
:::
