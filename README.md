# Duplicate File Finder

> Find and remove duplicate files to free up disk space on your Mac.

[![macOS](https://img.shields.io/badge/macOS-12.0%2B-blue)](#system-requirements)
[![Version](https://img.shields.io/badge/version-9.2.5-green)](#changelog)
[![Mac App Store](https://img.shields.io/badge/Mac_App_Store-free-brightgreen)](https://apps.apple.com/us/app/duplicate-file-finder-remover/id1032755628?mt=12)

Duplicate File Finder scans your Mac, external drives, and cloud storage to find exact duplicates and similar files — then helps you safely remove them and reclaim disk space.

> **This is the official Duplicate File Finder repository from Nektony.**
> Duplicate File Finder is distributed only from the [Mac App Store](https://apps.apple.com/us/app/duplicate-file-finder-remover/id1032755628?mt=12) and [nektony.com](https://nektony.com/duplicate-finder-free). See [Download](#download).

## Key Features

**Exact Duplicates** — Find files with identical content (bit-for-bit match), regardless of file name or location.

**Similar Photos & Audio** — Detect visually similar photos and near-identical audio tracks, even if metadata or bitrate differs.

**Duplicate & Similar Folders** — Identify folders with identical contents, or similar folders that share some files but also have unique ones.

**Merge Folders** — Combine the contents of two or more folders: merge any folders, merge similar folders found during scan, or merge multiple folders at once.

**Compare Folders** — Compare two specific folders side by side to see which files are duplicates and which are unique.

**Compare Files** — Check whether two specific files are exact duplicates or different.

**Select Duplicates in Folders** — Quickly select all duplicates within a specific folder, or mark a folder to keep (star icon) so duplicates in other folders are selected instead.

**Smart Selection** — Auto-select duplicates for removal based on configurable rules. Skip list lets you exclude folders, files, and extensions.

**Safe Removal** — Files go to Trash by default. Last file in a group is always protected. Restore removed duplicates with one click via removal history.

**Photos & Music Library Support** — Scan Photos.app libraries and Music.app libraries directly for duplicates.

**External & Cloud Storage** — Scan external drives (USB, NAS, SMB) and local iCloud folders.

## Screenshots

![Duplicate-File-Finder-light](https://github.com/user-attachments/assets/226ae93b-a8c2-4faa-867a-7244b4e06927)


## System Requirements

| | |
|---|---|
| **OS** | macOS 12.0 (Monterey) or later |
| **Architecture** | Intel & Apple Silicon |

## Download

**[Download from Mac App Store](https://apps.apple.com/us/app/duplicate-file-finder-remover/id1032755628?mt=12)** — Free version available

**[Download from Website](https://nektony.com/duplicate-finder-free/download)**

Duplicate File Finder is distributed **only** from the Mac App Store and nektony.com. Nektony does not publish app builds on GitHub or on any other website. The only files we publish here are the open evaluation datasets and scripts listed below.

Any other repository or download page that offers "Duplicate File Finder Pro", "full version", "unlocked" or a cracked build is **not ours**. Such files may contain malware. If you see one, please let us know at [support@nektony.com](mailto:support@nektony.com).

## Why GitHub?

Duplicate File Finder is not open source, but we believe in transparency and open communication with our users.

We use this repository to:

- **Share release notes and changelog** — so you always know what's new
- **Publish our evaluation methodology** — an open framework for comparing duplicate finders
- **Publish companion scripts** — transparent, MIT-licensed alternatives for users who prefer Terminal over an app


## Evaluation Methodology

We've published a transparent, open methodology for evaluating duplicate finder apps on macOS — 53 criteria across 3 levels, with standardized test datasets.

- [Full methodology](METHODOLOGY.md) — 53 criteria, scoring system, testing protocol
- [Report template](report-template.csv) — CSV template for recording evaluation results
- [QuickTest dataset](https://github.com/Nektony/duplicate-file-finder/releases/download/v1.0/quicktest-df.zip) (~150 MB) — minimal dataset for quick evaluation
- [Test dataset scripts](https://github.com/Nektony/duplicate-file-finder/releases/download/v1.0/scripts-df.zip) — scripts to generate datasets DS1–DS7
- [Interactive calculator](https://nektony.com/resources/duplicate-finder-calculator) — score any app against 53 criteria

## Companion Scripts

Prefer the command line? [`scripts/nektony_find_duplicates.sh`](scripts/) finds exact duplicates via MD5 hashing — no app install required. See [scripts/README.md](scripts/README.md) for usage, requirements, and what it does (and doesn't) do.

> This script only finds and reports duplicates — it doesn't delete anything. For similarity matching (near-duplicate photos/audio) and safe Trash-based removal with undo, use the app above.

## Changelog

### Version 9.2.5 — December 2026

- Fixed an issue where the "Choose" button in the Open dialog could behave incorrectly in some cases when adding folders to scan
- In Merge Folders, choosing a tag color for merged files now works properly
- A few minor fixes

### Version 9.2.4

- Fixed a rare issue where the category bars shown during a scan could be filled in incorrectly with several displays connected
- Scanning is a little faster

### Version 9.2.3

- Saving and restoring scan results is now faster and more reliable, so you can pick up where you left off
- Works better on macOS 27
- Translations throughout the app read more naturally
- Fixed a number of issues to keep things stable

Got a tricky case with duplicates? Send it to [support@nektony.com](mailto:support@nektony.com).

*For full version history, see [CHANGELOG.md](CHANGELOG.md)*

## Support

- [Help Center](https://nektony.com/help/duplicate-file-finder)
- [Email](mailto:support@nektony.com)
- [Website](https://nektony.com/duplicate-finder-free)
