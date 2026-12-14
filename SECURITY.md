# Security policy

Follow this page to report a security issue in this project.

## Supported versions

Security fixes go into the latest `3.x` release only. Before you report an issue, confirm that it affects the latest release or `main`.

| Version | Supported |
|---------|-----------|
| 3.x     | Yes       |
| 2.x     | No        |
| 1.x     | No        |
| 0.x     | No        |

## Report a vulnerability

Report a vulnerability privately, so it stays hidden until a fix is out. Use 1 of these channels:

- Open a [private security advisory](https://github.com/drevops/behat-screenshot/security/advisories/new). The same form opens from **Report a vulnerability** on the repository's **Security** tab.
- Email the details to [security@drevops.com](mailto:security@drevops.com).

Keep the details out of public issues, pull requests and discussions.

Include the following in your report:

- The affected version, or the commit on `main`
- What an attacker can do with the issue
- The steps to reproduce it, with a proof of concept when you have one
- Any fix or workaround you know of

## What happens after you report

We reply to every report within 7 days. After we confirm the issue, we agree a disclosure date with you and prepare the fix in a private fork.

We disclose the issue in a GitHub security advisory, published with the release that fixes it. The advisory credits you unless you ask to stay anonymous. It carries a CVE identifier when the issue needs one.

## Scope

This package is a development dependency that captures screenshots during Behat test runs. It reads the page content exposed by the Mink driver and writes files into a configured directory. It deletes files from that directory when `purge` is enabled, and it runs no external commands.

These issues are in scope:

- Token expansion producing unsafe file paths
- Writes or deletions escaping the configured directory
- Captured content reaching unintended locations
