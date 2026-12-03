# Tchap fork of lk-jwt-service

This repository is a fork of [element-hq/lk-jwt-service](https://github.com/element-hq/lk-jwt-service).
`main` contains a version released by Element, plus the Tchap changes.

To see everything Tchap adds, compare `main` with Element's tag, fetched directly from their repository (replace `v0.10.0` with the current Element version):

```bash
git fetch origin
git fetch --no-tags https://github.com/element-hq/lk-jwt-service.git refs/tags/v0.10.0
git diff FETCH_HEAD origin/main
```

## Rules

- Never force push to `main`, and never use "Sync fork" then "Discard commits": the Tchap changes would be lost.
- Start from Element's tags, not from their `main` branch, which contains unreleased code.
- One PR per change, with a commit prefixed with `TCHAP:`.
- Wrap each addition to an Element file with `:TCHAP:` and `end :TCHAP:`, when the file format allows comments.
- Name Tchap tags after the Element version, plus a Tchap number: `v0.10.0-tchap.1`, then `v0.10.0-tchap.2`.
- Push Tchap tags one by one, by name. Never use `git push --tags`: it would also push Element's tags.

## Update to a new Element version

Example with `v0.11.0`:

1. The first time only, add Element's repository as `upstream` and block pushes to it:

   ```bash
   git remote add upstream https://github.com/element-hq/lk-jwt-service.git
   git remote set-url --push upstream DISABLED
   ```

2. Fetch the Element version and merge it into a new branch:

   ```bash
   git fetch origin
   git fetch upstream --no-tags refs/tags/v0.11.0:refs/tags/v0.11.0
   git switch --no-track -c upgrade/v0.11.0 origin/main
   git merge v0.11.0
   ```

3. Resolve the conflicts and check that the `:TCHAP:` blocks are still there.
4. Read Element's release notes, especially the configuration changes.
5. Run the checks:

   ```bash
   cargo fmt --all --check
   cargo clippy --workspace --all-targets --locked -- -D warnings
   cargo test --locked
   ```

6. Open a PR to the `main` branch of this repository:

   ```bash
   gh pr create --repo tchapgouv/lk-jwt-service --base main
   ```

7. Merge it with "Create a merge commit", never "Squash" or "Rebase". Otherwise, the same conflicts come back at the next update.

## Release a version

The tag uses the Element version, followed by a Tchap number:

```bash
git fetch origin
git tag v0.10.0-tchap.1 origin/main
git push origin v0.10.0-tchap.1
```

The tag triggers the build of the `ghcr.io/tchapgouv/lk-jwt-service` image and creates a draft release. Review the draft on GitHub, then publish it.