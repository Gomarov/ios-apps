# Poker Preflop

A study app for tournament poker players. Choose the table size, seat, previous action and stack, and read a 13×13 chart: which hands to fold, call or raise. It is an educational tool, with no real-money play.

[App Store](https://apps.apple.com/app/id6774979452) · iPhone, iOS 17+ · 6 languages · on the App Store since October 2026

| Charts | Hand details | Editing | Dark mode |
|---|---|---|---|
| <img src="images/poker-charts.jpg" width="170" alt="Main screen with a 13 by 13 chart and pickers for position, action and stack"> | <img src="images/poker-hand-mix.jpg" width="170" alt="Sheet with the exact percentages for one hand"> | <img src="images/poker-edit.jpg" width="170" alt="Edit mode with brushes for painting the chart"> | <img src="images/poker-dark.jpg" width="170" alt="The app in light and dark mode"> |

## Built with

SwiftUI, StoreKit 2, zlib, Tuist. One dependency: TelemetryDeck for anonymous statistics, which can be turned off in Settings. The charts work offline.

## Architecture

```mermaid
flowchart TD
    UI["Features (SwiftUI + view models)"] --> Repo["Chart repository"]
    UI --> Policy["Policies: free and Premium, paywall timing"]
    Repo --> Pack["Active chart pack"]
    Repo --> Over["Override store: only edited cells"]
    Bundle[("Built-in pack, read-only")] --> Pack
    Support[("Application Support: user packs")] --> Pack
    File[".pokerpreflop file"] --> Import["Import: limits and validation"]
    Import --> Support
```

## Decisions

### Painting on a grid of 169 cells

**Problem.** In edit mode people paint a chart with a finger. A gesture on each cell loses fast swipes, and redrawing 169 cells on each touch is wasted work.

**Solution.**
- One drag gesture covers the whole grid, and the cell is calculated from the touch point. Small gaps between cells are ignored, so a diagonal swipe does not flicker.
- The grid and the cells are `Equatable` views, so SwiftUI can skip the cells that did not change.
- One stroke is one undo step. If the system interrupts the gesture, for example with a phone call, the stroke still ends correctly. `onEnded` is not called in that case, so the app watches `@GestureState`.
- Edits are applied in memory at once. Encoding and saving happen on a background queue.

### Store the difference, not the copy

The built-in pack is read-only. While a person edits, the app stores only the changed cells on top of the pack. If a cell is painted back to its original value, its record is deleted. So undo and reset are simple, and the original charts are always safe.

### Opening files from strangers

Players and coaches share chart packs as `.pokerpreflop` files. Inside, it is a ZIP archive with a manifest and one JSON file per chart. The app can open such a file directly from Messages or Files, so the content cannot be trusted.

- There are limits on the archive size, the number of entries and the unpacked size, so a small file cannot fill the memory.
- Folder names from the file are cleaned, so an archive cannot write outside its own folder.
- Every chart is validated: known hands only, and the four actions must add up to 100%.
- An import always creates a new pack. It never replaces existing charts.

**Trade-off.** I wrote a small ZIP reader instead of adding a library. It supports only the two methods that the format needs, and I have to maintain and test it myself.

### A paywall that waits

The rules for showing the paywall are in one separate policy type with unit tests, not spread across screens. On a Premium chart, the app waits for the subscription check before it shows the chart or an offer, so a paying user does not see a lock flash on the screen.

## Languages

English, Russian, German, Spanish, Brazilian Portuguese and Korean. Unit tests check that every string is translated, placeholders match, and plural forms are complete.

[← All apps](README.md)
