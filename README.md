<img src="images/logo.png" width="140" alt="M365 Migrator logo">

# M365 Migrator

Mail, contacts and calendar out of Microsoft 365, to any IMAP, CardDAV and CalDAV provider. Read-only at the source, resumable, verified.

**[Download the latest Windows installer](https://github.com/0z00z0/M365Migrator-releases/releases/latest)**

![The Dashboard with mail downloading while calendar and contacts upload.](images/crop-dashboard.png)

*Mail, calendar and contacts side by side, with speed and time left.*

![The Mail page: the Microsoft 365 source, the new mailbox as target, and the folder choice.](images/crop-colours.png)

*Source, target and folders, each in its own colour.*

![The Mail page during a migration, with progress, source and target.](images/crop-mail.png)

*Safe to stop at any moment: Start migration carries on without duplicates.*

![The mail folder list, each folder set to Migrate, Archive or Not selected.](images/crop-folders.png)

*Each folder migrated, archived to .mbox, or left behind.*

![The Log page with a calendar upload, its decision log, and a verify step naming what to do next.](images/crop-log.png)

*Verify compares source and target; every decision is logged.*

![The item log of a contacts upload, one line per contact with its result.](images/crop-items.png)

*Every item accounted for.*

## In short

### Mail to IMAP

Folder structure, read and flagged state, original dates.

### Contacts to CardDAV

Contact folders and photos included.

### Calendar to CalDAV

Repeating events stay as rules; attachments and privacy included.

### Microsoft 365 is only read

Sign-in in the browser with three read permissions, no app registration, no administrator.

### A copy on the PC first

Everything is downloaded before anything is uploaded.

### Only adds to the target

Items already there are skipped unless overwrite is chosen.

### Folder by folder

Move it to the new mailbox, keep it as an .mbox file, or leave it behind.

### Date filters

Only mail or events from a chosen date.

### Dry run

Previews every step and writes nothing.

### Resumes

After a stop or a closed app; what is already uploaded is not sent again.

### Throttling

The wait Microsoft 365 asks for is honoured before a retry.

### Verify

Compares what arrived with what was downloaded.

### Nothing fails silently

An item that cannot be fetched or written is named in the log.

### Passwords

Kept in the Windows Credential Manager.

### Signed installer

Per-user, updates itself between migrations.

## Install

- Run `M365Migrator-Setup-<version>.exe` from the latest release. Windows 10 (1809 or later) or
  Windows 11; per-user, no administrator rights.
- Updates install themselves when no migration is running.
- Each installer is Authenticode-signed by `CN=ZeroZero Software` (self-signed); updates install
  only when the signer matches. Each release's notes carry the installer's SHA-256.

The source code is not published here. Built by ZeroZero Software. MIT licence.
