# Privacy policy: DriveMapper Pro

Applies to DriveMapper Pro by Ronald Goodchild / REGTeches. Last updated: December 13, 2026.

**In short:** the program keeps its data on your own computer and sends nothing to us.

## What it stores, and why

| Data | Why | Where |
|---|---|---|
| Saved drives: drive letter, share path, username, label, protocol and MAC address for waking a server | To map your drives again | `network_vault.json` |
| Share passwords | To sign in to your shares | Windows Credential Manager, service name `DriveMapperPro`, one entry per drive letter |
| Sync profiles: names, source and destination folders, options | To run your syncs again | `sync_profiles.json` |
| Event log: time, server names, paths, sync commands and errors | To find out what went wrong | `drive_events.log` |

The three files are in the folder the program is started from.

**When passwords are stored as plain text:** if Windows Credential Manager cannot be used (the `keyring` component is missing), the program warns you and saves passwords as readable text in `network_vault.json` instead. The next time it starts with Credential Manager available, it moves them there and removes them from the file.

**The event log can contain secrets.** It records the full sync command. If you put a password inside a source or destination address, it ends up in the log and in the sync profile. Set such logins up in rclone instead.

The program also looks at the drives that are connected on your PC, to show their state.

## What it sends, and where

- **The servers and shares you enter:** your username and password, through Windows, to connect. A wake-up signal goes to your local network when you ask for it.
- **The destinations you choose for a sync:** the files in the folders you select. Cloud, FTP, SFTP and WebDAV go through [rclone](https://rclone.org), a separate program that keeps its own logins in its own configuration file. Local folders and shares go through robocopy, which is part of Windows.

A sync can change or delete files at the destination, depending on the options you choose. Use the test run first.

## How it is protected

Windows Credential Manager protects the passwords for your Windows account. The JSON files and the log are not encrypted: anyone who can open the folder can read server names, paths and usernames, and passwords if the plain-text case above applies.

## How long it is kept, and how to delete it

Everything stays until you delete it. Deleting a saved drive in the program also deletes its password from Credential Manager. Deleting a sync profile removes it from `sync_profiles.json`. The log is never emptied by itself.

To delete everything: delete your saved drives in the program, close it, then delete `network_vault.json`, `sync_profiles.json` and `drive_events.log`. Check Windows Credential Manager for entries named `DriveMapperPro`. Uninstalling or deleting the EXE does not remove these files or passwords. Files you synced stay where you sent them, and rclone keeps its own configuration.

## Who receives data

REGTeches and Ronald Goodchild receive nothing. The program has no telemetry, no advertising, no account with us and no server of ours. Data leaves your computer only for the connections listed above, which you set up or start yourself. The companies behind those services handle what they receive under their own privacy policies.

Downloading from GitHub, winget or Scoop is covered by the privacy policies of those services.

## Your consent and choices

Everything stored is something you typed in, or the result of a task you started or switched on. Every field for logins and alerts is optional. You can clear it, switch the feature off, or delete the files at any time.

## Other people's data

If you enter someone else's details, such as a phone number for alerts, make sure they agree to it.

## Changes and contact

Changes to this policy are made in this file; its history on GitHub shows every version. Questions: open an issue in this repository. To report a security problem, use "Report a vulnerability" on the Security tab. Please do not put passwords or private addresses in an issue.
