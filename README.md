<div align="center">
<img src="images/logo.png" width="160" alt="M365 Migrator logo">
<h1>M365 Migrator</h1>
<p>Move your email, calendar and contacts out of Microsoft 365 to a new provider.</p>
<p><a href="https://github.com/0z00z0/M365Migrator-releases/releases/latest"><b>Download the latest Windows installer</b></a></p>
</div>

<table>
<tr>
<td width="50%" valign="top"><h3>Take it all with you</h3><p>Email, calendar and contacts, moved to your new provider.</p></td>
<td width="50%" valign="top"><h3>Your old account is left alone</h3><p>Nothing there is changed or deleted.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><h3>Try before you move</h3><p>A test run shows what would happen, without moving anything.</p></td>
<td width="50%" valign="top"><h3>You decide what comes along</h3><p>Move a folder, save it on your PC, or leave it behind.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><h3>Stop whenever you like</h3><p>Carry on later from where you were, without starting over.</p></td>
<td width="50%" valign="top"><h3>See that everything arrived</h3><p>The app checks the new account and tells you if anything is missing.</p></td>
</tr>
</table>

<br>

<p align="center">
<img src="images/crop-dashboard.png" alt="The Dashboard with mail downloading while calendar and contacts upload.">
<br>
<em>Mail, calendar and contacts side by side, with speed and time left.</em>
</p>
<br>

<p align="center">
<img src="images/crop-colours.png" alt="The Mail page: the Microsoft 365 source, the new mailbox as target, and the folder choice.">
<br>
<em>Source, target and folders, each in its own colour.</em>
</p>
<br>

<p align="center">
<img src="images/crop-folders.png" alt="The mail folder list, each folder set to Migrate, Archive or Not selected.">
<br>
<em>Each folder migrated, archived to .mbox, or left behind.</em>
</p>
<br>

<p align="center">
<img src="images/crop-mail.png" alt="The Mail page during a migration, with progress, source and target.">
<br>
<em>Safe to stop at any moment: Start migration carries on without duplicates.</em>
</p>
<br>

<p align="center">
<img src="images/crop-items.png" alt="The item log of a contacts upload, one line per contact with its result.">
<br>
<em>Every item accounted for.</em>
</p>
<br>

<p align="center">
<img src="images/crop-log.png" alt="The Log page with a calendar upload, its decision log, and a verify step naming what to do next.">
<br>
<em>Verify compares source and target; every decision is logged.</em>
</p>
<br>

## In short

<table>
<tr>
<td width="50%" valign="top"><h3>Mail to IMAP</h3><p>Folders, read and flagged state, original dates.</p></td>
<td width="50%" valign="top"><h3>Contacts to CardDAV</h3><p>Folders and photos included.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><h3>Calendar to CalDAV</h3><p>Repeating events and attachments included.</p></td>
<td width="50%" valign="top"><h3>Only adds to the target</h3><p>Items already there are skipped.</p></td>
</tr>
<tr>
<td width="50%" valign="top"><h3>Nothing fails silently</h3><p>A failed item is named in the log.</p></td>
<td width="50%" valign="top"><h3>Signed installer</h3><p>Per-user, updates itself.</p></td>
</tr>
</table>

## Install

- Run `M365Migrator-Setup-<version>.exe` from the latest release. Windows 10 (1809 or later) or
  Windows 11; per-user, no administrator rights.
- Updates install themselves when no migration is running.
- Each installer is Authenticode-signed by `CN=ZeroZero Software` (self-signed); updates install
  only when the signer matches. Each release's notes carry the installer's SHA-256.

The source code is not published here. Built by ZeroZero Software. MIT licence.
