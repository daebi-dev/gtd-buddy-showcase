<p align="center">
  <img src="assets/icon.png" width="120" alt="GTD Buddy app icon">
</p>

<h1 align="center">GTD Buddy</h1>

<p align="center">
  <b>A "Getting Things Done" app for iPhone and Mac, with its own serverless sync engine.</b><br>
  Swift · SwiftUI · SwiftData · Swift Charts · Swift Testing
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Swift-6.2-F05138?logo=swift&logoColor=white" alt="Swift 6.2">
  <img src="https://img.shields.io/badge/Platforms-iOS%20%7C%20macOS-000000?logo=apple&logoColor=white" alt="iOS and macOS">
  <img src="https://img.shields.io/badge/Tests-70-2EA44F" alt="70 tests">
  <img src="https://img.shields.io/badge/Status-personal%20project-F2C94C" alt="Personal project">
</p>

> **About this page.** I built GTD Buddy for my own daily life. I am considering releasing it publicly, so the source code stays private for now. This page shows what the app does and how it is built.

<p align="center">
  <img src="screenshots/iphone-inbox.png" width="200" alt="Inbox on iPhone">
  <img src="screenshots/iphone-clarify.png" width="200" alt="Guided clarify flow">
  <img src="screenshots/iphone-next-actions.png" width="200" alt="Next actions with 2-minute tasks and context labels">
  <img src="screenshots/iphone-weekly-review.png" width="200" alt="Weekly review">
</p>
<!-- Mac screenshot to add later: screenshots/mac-main.png (width 820) -->

## Why I built it

Ideas in the shower, tasks hidden in chats, reminders on sticky notes. My head had become my to-do list, and it was not a good one.

The *Getting Things Done* method gave me a system: capture everything, decide what it means, always know the next step. What I could not find was an app that follows the method closely, runs on both my iPhone and my Mac, and syncs without a subscription or a backend of its own. So I built it myself.

GTD Buddy started as a tool for my own everyday life. It turned into one of my biggest projects, including a sync engine I wrote from scratch.

## What it does

GTD Buddy implements David Allen's *Getting Things Done* method: get everything out of your head, decide what each item means, and always know your next action.

- **Capture** in seconds, including voice dictation (Speech framework)
- **Clarify** each inbox item in a guided flow: next action, project, waiting for, someday/maybe, or trash
- **Organise** with projects, contexts and areas of focus
- **Review** with a dashboard, calendar, guided weekly review, search and statistics (Swift Charts)
- **Own your data:** CSV import and export, JSON backups, automatic backups and a recovery screen
- **Native on Mac:** the same target runs as a real Mac app with a sidebar and keyboard shortcuts, not an iPad port

## Engineering highlights

### Sync without a server

Most apps sync through CloudKit or a backend. CloudKit needs a paid developer account, and a backend means hosting and user accounts. I built a file-based sync engine that works through any iCloud Drive folder the user picks.

```mermaid
flowchart LR
    subgraph iPhone
        A[(SwiftData)] --> B[Change detection<br>local ledger]
    end
    subgraph Mac
        C[(SwiftData)] --> D[Change detection<br>local ledger]
    end
    B -->|writes own file| F["iCloud Drive folder<br>device-A.json<br>device-B.json"]
    D -->|writes own file| F
    F -->|reads all other files| M[Merge<br>last-write-wins per record<br>tombstones for deletes]
    M --> A
    M --> C
```

- **One file per device.** Each device only ever writes its own file, so two devices never overwrite each other. This avoids write conflicts between devices entirely.
- **Last-write-wins per record**, not per file. Every task, project, context and review carries its own modification timestamp.
- **Tombstones** mark deletions, so a deleted task does not come back from a device that was offline.
- **Dependency-aware apply order:** areas and contexts are applied before projects, projects before tasks, so references always resolve.
- **Fault isolation:** a record that cannot be decoded (for example from a newer app version) is set aside together with everything that depends on it and retried later, instead of breaking the whole sync.
- **Duplicate merging:** default lists that got different IDs on different devices are merged deterministically, so every device picks the same winner.
- **Backups before risky steps:** before pairing a device and before applying incoming deletions, the app writes a backup. File access uses `NSFileCoordinator`, as iCloud Drive requires.

### Architecture

- **SwiftUI + SwiftData**, feature-based folder structure (Inbox, Projects, Review, Calendar, Stats, Settings, ...)
- **Pure merge logic** with no SwiftData and no file access, so it can be tested in isolation
- **Swift 6.2 concurrency** with main-actor default isolation
- **Swift Package for the core:** models, services and the sync engine compile as a separate package, so the logic tests run with `swift test` on the Mac in seconds, without a simulator

### Testing

- **70 tests** with Swift Testing, covering sync merge rules, change detection, tombstones, backups, CSV import/export, store recovery and date logic
- Tests only use temporary folders and in-memory databases, so real user data is never touched

## Tech stack

| Area | Technology |
|---|---|
| Language | Swift 6.2 |
| UI | SwiftUI (iOS and native macOS) |
| Persistence | SwiftData |
| Sync | Custom engine on iCloud Drive, `NSFileCoordinator`, JSON, CryptoKit |
| Charts | Swift Charts |
| Platform APIs | Speech, UserNotifications, UniformTypeIdentifiers |
| Testing | Swift Testing, Swift Package Manager |

## Numbers

| | |
|---|---|
| Swift code | ~8,900 lines in 54 files |
| Automated tests | 70 |
| Platforms | iPhone and Mac from a single target |
| Language of the app | German |

## Status

In daily use on iPhone and Mac and still growing.

## Contact

Built by **Ebenezer**, software engineer in Hamburg. The case study on my website explains the app in more detail: [gtd-buddy](https://ebenezer.daebi.workers.dev/projekte/gtd-buddy). For questions or feedback, use the [contact form](https://ebenezer.daebi.workers.dev/#kontakt).

<sub>© Ebenezer. All rights reserved. This repository contains no source code of the app.</sub>
