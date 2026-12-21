---
title: Privacy Policy
layout: page
permalink: /privacy.html
description: Privacy policy for home-server-backup, a private backup tool that stores encrypted backups in its owner's Google Drive.
---

# Privacy Policy — home-server-backup

_Last updated: December 21, 2026_

## What this is

home-server-backup is a private tool used only by its owner, Rafael Torres, to back up the owner's home server to the owner's own Google Drive. It is not offered to, or used by, anyone else.

## Google user data accessed

home-server-backup uses only the `https://www.googleapis.com/auth/drive.file` scope. With it, the app can access only the files in the owner's Google Drive that the app created itself. It cannot see, read or change any other file in the Drive. It does not access email, contacts, profile information or any other Google service.

## How the data is used

The app uploads, lists, reads back (to verify backups and restore them) and deletes (when old backups expire) the backup files it created. It does nothing else with Google user data.

## Storage

The backup files stay in the owner's Google Drive. They are encrypted on the owner's server (with restic) before they are uploaded, so their contents are never stored in readable form. The OAuth credentials are kept in the owner's encrypted configuration and, on the owner's own devices, in files that only the owner's administrator account can read. They are never shared.

## Sharing

No data is sold, shared or transferred to any third party. The app uses no analytics, advertising or tracking. This website sets no cookies of its own. It loads icons from Font Awesome (fontawesome.com), whose servers receive the visitor's IP address, as with any web request.

## Retention and deletion

Backups are kept according to the owner's retention schedule and are deleted automatically when they expire. Deleted files are moved to the Drive trash, which Google empties after 30 days. Access granted to the app can be revoked at any time at [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions).

## Limited Use

home-server-backup's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Contact

Questions about this policy can be sent to [{{ site.email }}](mailto:{{ site.email }}).
