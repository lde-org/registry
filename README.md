# lde registry

The packages you get with `lde add`. Browse them at [lde.sh/registry](https://lde.sh/registry).

This repository has no code of the packages. Each one is a small JSON file in [`packages/`](packages) which says where its source is, and which commit belongs to which version.

## Publish a package

```sh
lde login      # once
lde publish    # in your project
```

This opens a pull request here for the version in your `lde.json`. Push your commit first. `lde publish --dry-run` only shows what it would do.

| You publish | What happens |
| --- | --- |
| a new package | A bot checks it, and a maintainer merges it. The name is then yours. |
| a new version of your package | It is checked and merged by itself. |
| a version of someone else's package | It is refused. |

A published version never changes. If something is wrong with it, publish a new one, or [revoke](#revoke-a-version) it.

## Names

`json` or `yourname/json`: lowercase letters, digits, `-` and `_`. A name starts with a letter, ends with a letter or digit, and has at most 128 characters.

The part before the slash is a **namespace**. It has at least 3 characters, and only its owner can publish in it. Ask for one at [lde.sh/registry/claim](https://lde.sh/registry/claim), or open an issue with this text:

```
/request-namespace yourname
```

A maintainer has to approve it.

## What is in a file

`lde publish` writes it for you. This is `packages/hood.json`, shortened:

```json
{
	"name": "hood",
	"description": "Cross platform graphics API for LuaJIT",
	"authors": ["David Cruz <david@bycruz.dev>"],
	"git": "https://github.com/bycruz/hood.git",
	"branch": "master",
	"versions": {
		"0.1.0": {
			"commit": "5d4bb28703d8f1c17a0e241810145194a51042f0",
			"sha256": "59193072dae56a10f1e2e8b065b96c18f23358fecb266cd0f399082b4ebf063b"
		}
	}
}
```

| In a version | Meaning |
| --- | --- |
| `commit` | The commit to download. Old versions may have only this, as text. |
| `sha256` | The hash of the download. lde refuses it if it is different. |
| `git`, `branch` | Only if this version is somewhere else than the package. |
| `archive` | The address of a tarball, instead of a commit. Needs `sha256`. |

A package can also have a `license` and up to 10 `tags`. The [schema](schemas/registry.schema.json) has every rule.

## Change a package

These need a pull request by hand.

### Revoke a version

Add it to `revoked`. `lde add` and `lde update` then skip it, and asking for exactly this version is an error.

```json
"revoked": ["1.0.0"]
```

Only a maintainer can take that back.

### Add an owner

Append their GitHub id to your package or namespace in [`authority.json`](authority.json). You can find the id at `https://api.github.com/users/<name>`. A maintainer merges it.

## How safe is it?

The hash proves that you get what was published, even if the repository was changed since. It does not prove that the code is good: nobody reviews packages here. If one is harmful, please [open an issue](https://github.com/lde-org/registry/issues).

---

Running this registry, or your own? See [MAINTAINING.md](MAINTAINING.md).
