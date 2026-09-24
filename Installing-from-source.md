# Installing a package from source

A release is normally a **binary**: `MVPKG install <name>` downloads the
pre-built tar and unpacks it whole, compiling nothing. A **source install**
clones the package's own repository instead and builds it here, leaving an
editable working copy you can change, rebuild and pull.

There are two ways to end up with one — you ask for it, or there is no binary
to be had.

## Prerequisite: the git package

Source installs clone through the git engine (libgit2, no shell), so the git
package has to be installed first:

```
MVPKG install mvx-lang/git
```

Without it you get a direct answer rather than a failed build:

```
mvpkg: source installs need the git package — MVPKG install mvx-lang/git
```

## Asking for it: `--source`

```
MVPKG install <name>[@ref] [--source [<dir>]]
```

```
MVPKG install mvx-lang/cmd --source
MVPKG install mvx-lang/cmd@dev --source
MVPKG install mvx-lang/cmd --source /u/work/cmd
```

`<dir>` is where the working copy lands. Left out, it is the package's short
name under `$HOME` — `mvx-lang/cmd` becomes `$HOME/cmd`. A relative path is
taken as relative to `$HOME` too, so the clone is somewhere writable rather
than wherever the account happens to sit.

`@ref` is any ref the repository has: a branch, a tag, a commit.

## Getting it without asking: the automatic fallback

With no `--source` and no `@ref`, MVPKG still builds from source when the
registry serves **no binary for this system and machine** and the package
records a source repository. This is not a fallback you have to opt into — a
package that has never published an artifact for your platform simply installs
from source.

With no binary *and* no git package, it stops and says which is missing rather
than reporting that it installed nothing:

```
mvpkg: no compatible release for linux/x86_64 — install the git package to build from source
```

## What an install actually does

1. Clones the repository (checking out `@ref` if given). The clone sets up the
   working tree and `origin`, which is what lets `MVPKG update` pull it later.
2. Installs the package's **build dependencies** — see below.
3. Builds and deploys the working copy through the **same declarative path a
   binary install uses**: fold native CallC code, catalog, deploy the verbs and
   files the manifest declares. There is no package-supplied build script, on
   purpose: a source install runs no code the manifest did not describe.

## Build dependencies

A source install compiles, so anything needed *to build* has to be present
first — mvpkg itself supplies the shared `PLATFORM.H` that managed packages
`$INCLUDE`, for instance. Those are declared separately from runtime
dependencies:

```json
{
  "dependencies":    ["mvx-lang/getopt"],
  "devDependencies": ["mvx-lang/mvpkg"]
}
```

In `PKG` they are the lines marked `+`. They are read from the **cloned
working copy's** manifest, so the clone happens first; anything already in this
account's lock is reported and skipped rather than reinstalled. A binary
install receives an already-compiled package and pulls none of them.

## What gets recorded

| Where | What |
|---|---|
| store `SRC.<key>` | the working-copy path, so `MVPKG update` can find it |
| store `installed` | the package at version `source` |
| account lock | version `source`, plus the ref and the **resolved commit SHA** |

The lock pins the commit, not the ref, deliberately: `dev` today and `dev` next
week are different trees, so pinning the name would reproduce a *name* rather
than a build. If the engine cannot report the SHA the pin is left empty — that
costs reproducibility, not the package.

## Updating a source install

```
MVPKG update <name>
```

`MVPKG update` notices the installed version is `source` and fast-forwards the
working copy with a pull, then rebuilds and redeploys so the pulled — or
locally edited — source goes live. Your own commits in that working copy are a
normal git situation; the pull is a fast-forward, not a reset.

## Seeing which installs are source

```
MVPKG list
```

A source install shows its version as `source` rather than a number.
