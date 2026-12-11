# Releasing

Follow this guide to release a new version of this project. It's for maintainers with write access to the repository. To change the code, follow [`CONTRIBUTING.md`](CONTRIBUTING.md).

## What a release publishes

A release publishes a version tag and its release notes. It attaches no assets. Composer installs each version straight from its tag.

A version tag is 3 numbers with an optional suffix, such as `3.2.0` or `3.2.0-rc.1`, with no `v`. Tag only commits on `main`.

The `Draft release notes` workflow keeps a draft release on the **Releases** page. It adds a line for every pull request merged into `main`.

## Release a version

A release starts on the repository's **Releases** page. Publishing the draft creates its tag.

To release a version:

1. On the **Releases** page, click **Edit** on the draft release. Without a draft, click **Draft a new release**.
2. Set the tag to the new version, such as `3.2.0`, with `main` as the target.
3. Optional: Edit the release notes.
4. Click **Publish release**. GitHub creates the tag.
5. Confirm that the release shows the new tag and is marked **Latest**.

## Change the release process

The maintainers decide how this project releases. When the process changes, update this guide in the same pull request as the change. Keep these parts of the guide current:

- Where a release starts, and the buttons or commands that start it
- What a release publishes, and where
- The secrets and settings a release needs
- The checks that confirm a release worked

The [Scaffold release documentation](https://getscaffold.dev/ci/release) explains the release workflows a project can add.
