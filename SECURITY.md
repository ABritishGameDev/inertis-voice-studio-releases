# Security

## Reporting a vulnerability

Please do not open a public issue for a security problem.

Use the [Inertis Studios contact page](https://inertisstudios.co.uk/contact/) and say that it is a security report. Leave the technical details out until we reply with a private way to send them.

Helpful details: the version, your Windows version, what an attacker could do, and the steps to reproduce it. Please remove personal data and credentials from anything you attach.

## Which versions get fixes

Only the newest release is supported. Voice Studio is in public preview, and fixes ship in a new version rather than as patches to old ones.

## What to know about the current release

- The installer is **not code-signed**. Check its SHA-256 as described in [INSTALLATION.md](INSTALLATION.md).
- Every update offered inside the app is checked against its published SHA-256 before it runs.
- Setup downloads from PyPI, the official PyTorch and Python build sources, and Hugging Face. Model files are checked against known SHA-256 values.
- The optional Local API only accepts connections from your own computer and needs the token shown in the app. Keep that token private.
- Only import voice packs and project files from people you trust.
