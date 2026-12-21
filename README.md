# M365 Migrator

M365 Migrator moves mail, contacts and calendar out of Microsoft 365 to any provider that speaks
the open standards: mail to IMAP, contacts to CardDAV and calendar to CalDAV. Access to Microsoft 365
is read-only, and the app runs on the computer itself.

This repository holds the signed Windows installers and their release notes. The source code is not
published here.

## Install

- Download `M365Migrator-Setup-<version>.exe` from the
  [latest release](https://github.com/0z00z0/M365Migrator-releases/releases/latest) and run it.
- The installer is per-user and needs no administrator rights.
- Installed copies check this page for a newer version and offer to install it.

## Verify a download

- Each installer is Authenticode-signed by `CN=ZeroZero Software`.
- Each release's notes carry the installer's SHA-256.

Built by ZeroZero Software. MIT licence.
