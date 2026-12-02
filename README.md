# numeric-lua organization profile

This repository holds the public organization profile in `profile/README.md`,
the organization-wide agent policy in `AGENTS.md`, and the support policy in
`SUPPORT.md`.

The organization is being bootstrapped from local checkouts. See the workspace
`README.md` next to the repositories for the architecture and dependency rules.

The permanent project service rotates the library repositories listed in
`numeric-lua-agents/service/scheduler.py`; the queue scheduler is limited to the
repositories configured in `~/.config/numeric-lua/agents.toml`. This repository
(`.github`) and `numeric-lua-agents` are coordinator-only and are deliberately
excluded from both. No agent may release, tag, bump a version, or change
organization settings.

## Releases

`.github/workflows/release.yml` is the reusable release workflow. Each library
repository calls it from a short `.github/workflows/release.yml` triggered by a
`v*` tag.

The workflow does **not** tag, bump versions, or edit rockspecs. The coordinator
does that first, on `main`, and then pushes an annotated tag:

```sh
git tag -a v0.35.0 -m "luatorch 0.35.0"
git push origin v0.35.0
```

On the tag the workflow:

1. rejects tags whose commit is not on `main`, tags that already have a
   release, and tags whose version disagrees with the repository's version
   constant or versioned rockspec; a lightweight tag is accepted with a
   warning (annotated tags are preferred because they carry the release
   message);
2. creates the GitHub release from the matching `CHANGELOG.md` section, falling
   back to generated notes when the changelog has no section for that version
   (`lua-notebooks` is the current example);
3. attaches the versioned rockspec;
4. uploads that rockspec to LuaRocks when the organization secret
   `LUAROCKS_API_KEY` is visible to the repository. The callers already pass
   `publish_luarocks: true`; without the secret the step is skipped with a
   notice instead of failing.

Every caller also exposes a manual dispatch. It requires `version:` and
defaults to `dry_run: true`, which runs all the checks and prints the notes
without creating anything — use it to rehearse a release:

```sh
gh workflow run release.yml -f version=0.35.0          # dry run, safe
gh workflow run release.yml -f version=0.35.0 -f dry_run=false
```

The second form is equivalent to pushing the tag and is only for recovering a
release that a tag push could not create.

`publish_only: true` skips the GitHub release entirely and only (re)uploads the
versioned rockspec to LuaRocks. Use it when the release exists but the package
does not — for example after the secret was added late:

```sh
gh workflow run release.yml -f version=0.35.0 -f publish_only=true -f dry_run=false
```

### Enabling LuaRocks

One organization secret, `LUAROCKS_API_KEY`, with the key from
`~/.luarocks/upload_config.lua` (never a file in a repository), visible to the
library repositories. The callers already set `publish_luarocks: true`;
`luar` is not a rock and leaves it off. A release never modifies an existing
LuaRocks version: LuaRocks rejects a duplicate upload, and the workflow does not
pass `--force`.

### What stays manual

- Choosing the version, editing the rockspec, and moving `## Unreleased` to
  `## X.Y.Z` in `CHANGELOG.md`.
- Running the repository's own test suite before tagging. The release workflow
  trusts the tag; it deliberately does not rebuild luatorch, luar, or
  lua-polars, which would need libtorch, a C toolchain, and Cargo on the
  runner.
- Announcing the release.
