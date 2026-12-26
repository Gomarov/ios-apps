# Askesa

An offline tracker for vows: you give something up, or start a habit, for a fixed number of days and for a goal that you name.

[App Store](https://apps.apple.com/app/id6751108445) · iPhone, iOS 18+ · 8 languages · on the App Store since May 2026

| Home | Calendar | Giving your word | Finish |
|---|---|---|---|
| <img src="images/askesa-home.jpg" width="170" alt="Home screen with two active vows, their progress and buttons to mark today"> | <img src="images/askesa-calendar.jpg" width="170" alt="Vow details: day 18 of 40 and a calendar with completed days"> | <img src="images/askesa-oath.jpg" width="170" alt="Text of the vow with a button Hold to give your word"> | <img src="images/askesa-finish.jpg" width="170" alt="Completed vow with a card to share"> |

## Built with

SwiftUI, WidgetKit, App Intents, StoreKit 2, UserNotifications, Swift actors, Tuist. No third-party dependencies, no server, no accounts, no analytics.

## Architecture

```mermaid
flowchart TD
    App["App (SwiftUI)"] --> Repo["Repository (in memory)"]
    Repo --> Store["AskesaFileStore (actor)"]
    Widget["Widget"] --> Intent["MarkDayDoneIntent"]
    Intent --> Store2["AskesaFileStore (actor)"]
    Store --> File[("JSON file in the App Group")]
    Store2 --> File
    subgraph Core["AskesaCore: shared framework"]
        Store
        Store2
    end
```

The app and the widget are two separate processes. They share one framework, `AskesaCore`, with the model, the file store and the merge rules. So the widget cannot calculate a day or read a file in its own way.

## Decisions

### Two processes, one file

**Problem.** A person marks the day in the widget while the app is in the background with an older copy of the data. The next save in the app would erase that mark. A Swift actor does not help here, because it protects data inside one process only.

**Solution.** Reading and writing happen under one `NSFileCoordinator` lock. The store remembers what it last saw on disk. If the file is different now, another process changed it, and the store merges both versions before writing: for each day, the later mark wins.

**Trade-off.** This is more code than a shared database would need. In return, the data is one readable JSON file, easy to migrate and to test. A unit test covers this exact case: a widget mark, then a save from the app with older data.

### A damaged file must not erase history

**Problem.** The simplest code returns an empty list when decoding fails. The person sees no vows, creates a new one, and the save overwrites months of history.

**Solution.** The store has three different results: no file yet, loaded, and unreadable now (for example, before the first unlock after a restart). An unreadable file is never overwritten. A damaged file is copied aside first. If only one record is damaged, the others still load.

### Privacy instead of sync

I wrote iCloud sync with `CKSyncEngine`, and then switched it off. People write very personal things in this app, and "your data stays on your phone" is easier to trust without exceptions. The cost is real: there is no sync between devices. The vows are still part of the normal device backup.

The merge rules written for sync were not wasted. The app and the widget use them now.

### Liquid Glass on iOS 26, and still good on iOS 18

All version checks for bars, sheets and buttons are in one file of small view modifiers. Screens do not contain `if #available` for this. On iOS 26 the system draws the glass, and the app does not paint over it. On iOS 18 the same modifiers give an opaque bar.

### VoiceOver reads a card as one sentence

A card has an icon, a title, a day counter, a progress bar, a goal and two buttons. VoiceOver reads it as one phrase, and the two marks for today are custom actions. The app also respects Reduce Motion.

## Languages

English, Russian, Ukrainian, German, French, Spanish, Brazilian Portuguese and Hindi. A script checks that every string exists in every language and that placeholders match.

## Credits

Two other developers contributed to early versions in 2024 and 2025.

[← All apps](README.md)
