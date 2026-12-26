# Maintaining the registry

How the automation works, and how to set it up. To publish a package, see the [README](README.md).

## What runs when

| Workflow | When | What it does |
| --- | --- | --- |
| `check-pr` | a pull request changes packages or ownership | Checks it, then comments and approves, merges, asks for changes, or closes it |
| `record-metadata` | packages changed on `master` | Records new owners and dates, then starts `index` |
| `index` | after `record-metadata` | Writes `index.json` to the `dist` branch, which the website reads |
| `namespace-request` | an issue or a comment | Creates a namespace once it is approved |
| `migrate` | by hand | Runs a script from [`scripts/`](scripts/README.md) |

They install the nightly lde. The code is Lua: entry points in `src/`, modules in `src/registry/`. Run the tests with `lde test`.

## Your part

- **New packages:** merge the pull request once the bot has approved it. Look at the name: is it squatting, or close to a known one?
- **Namespaces:** comment `!approve` on the issue. Its author becomes the owner.
- **New co-owners:** merge the pull request once the bot has approved it.

## What the bot decides

| Result | Reason |
| --- | --- |
| Merged | An owner or admin adds exactly one version, or only revokes some |
| Approved, waits for you | A new package, a deleted one, or a change of `authority.json` or `last-updated.json` |
| Changes requested | The JSON does not fit the schema, or the name does not fit the path |
| Closed | Not an owner; an existing version changed or was removed; not exactly one new version; a package was renamed |

Admins may edit packages of others, un-revoke versions, remove owners, and edit `last-updated.json`. The rules for versions apply to them as well, so changing one has to go around the bot.

## Files

**`authority.json`** says who owns what, by GitHub id, as names can change. `top` has the packages without a namespace, and `namespaces` the rest: the owner of `foo` owns every `foo/…`.

**`last-updated.json`** has the first and the last release of each package. The dates come from the history of this repository, never from a package. Existing dates are never moved back, so you can correct one by hand. `"backfilled": true` marks dates which were worked out later, with:

```sh
lde run src/backfill.lua    # needs the whole history, so no shallow clone
```

## Set it up

### The bot

The workflows act as a GitHub App:

1. Create one under Settings → Developer settings → GitHub Apps, with read and write access to **Contents**, **Pull requests** and **Issues**.
2. In the repository, add the variable `REGISTRY_APP_ID` (or the client ID as `REGISTRY_APP_CLIENT_ID`) and the secret `REGISTRY_APP_PRIVATE_KEY`.
3. Install the app on the repository. `Not Found - .../get-a-repository-installation-for-the-authenticated-app` means that this is missing, or that the key belongs to another app.
4. Allow `pull_request_target` in the Actions event policy, which GitHub blocks by default in public repositories since December 2026.

`check-pr` needs `pull_request_target` to answer pull requests from forks. It never runs their code: it checks out `master` and only reads the changed files with `git show`.

Commits are made as `robolde`. The secrets `REGISTRY_BOT_NAME` and `REGISTRY_BOT_EMAIL` change that.

### Login

`lde login` and the website use a separate OAuth App, as the bot cannot write to a user's fork:

1. Create an OAuth App with the callback `https://lde.sh/api/auth/callback`, and enable **Device flow**.
2. Give the website its secret as `GITHUB_CLIENT_SECRET` (`wrangler secret put`), and its ID as `GITHUB_CLIENT_ID`.
3. In lde, set `github.clientId` in `~/.lde/config.json`, or `LDE_GITHUB_CLIENT_ID`.

Steps 2 and 3 only need the ID if it is not the official app. lde asks for `public_repo offline_access` and has no secret.
