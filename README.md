# iOS apps: case studies

I design, build and ship my own iOS apps. Their source code is private, so this repository shows the work in another way: screenshots, architecture, and the decisions I would explain in a code review.

| | App | What it is | Built with |
|---|---|---|---|
| <img src="images/askesa-icon.png" width="64" alt="Askesa app icon"> | **[Askesa](askesa.md)** · [App Store](https://apps.apple.com/app/id6751108445) | Offline tracker for personal vows and habits | SwiftUI, WidgetKit, App Intents, StoreKit 2, 8 languages |
| <img src="images/poker-icon.png" width="64" alt="Poker Preflop app icon"> | **[Poker Preflop](poker-preflop.md)** · [App Store](https://apps.apple.com/app/id6774979452) | Preflop study charts for tournament players | SwiftUI, StoreKit 2, custom file format, 6 languages |

## Worth reading first

- [Two processes, one file](askesa.md#two-processes-one-file): how a widget tap survives when the app saves an older copy of the data.
- [A damaged file must not erase history](askesa.md#a-damaged-file-must-not-erase-history): what the app does when its data cannot be read.
- [Painting on a grid of 169 cells](poker-preflop.md#painting-on-a-grid-of-169-cells): one gesture, one undo step, and no disk work on the main thread.
- [Opening files from strangers](poker-preflop.md#opening-files-from-strangers): importing an archive that somebody sent in a chat.

## How I work

- The product spec lives in the repository and changes together with the code.
- Projects are generated with [Tuist](https://tuist.dev), so there are no conflicts in project files.
- Changes go through small pull requests, also when I work alone.
- I use AI coding agents. I write the specs, review the changes and decide what ships.

## Contact

[LinkedIn](https://www.linkedin.com/in/pavel-gomarov-47376216a) · [GitHub](https://github.com/Gomarov)

---

© 2026 Pavel Gomarov. All rights reserved. Texts and images are here for reading, not for reuse.
