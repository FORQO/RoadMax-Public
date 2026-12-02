# RoadMax

[Русская версия](README.md)

RoadMax is an offline whiteboard for Windows and macOS. Keep your notes, PDFs and project files on one board. Boards and attachments stay on your computer. This public repository hosts desktop downloads, examples and user documentation.

| RoadMax downloads | How to open it |
| --- | --- |
| [Windows 10/11 · x64 Portable · 2.5.7](https://github.com/FORQO/RoadMax-Public/releases/download/v2.5.7/RoadMax-Portable-2.5.7.exe) | Run the EXE. |
| [macOS 13+ · Apple Silicon · archived 2.4.0](https://github.com/FORQO/RoadMax-Public/releases/download/v2.4.0/RoadMax-2.4.0-macOS-arm64.dmg) | Open the DMG and drag RoadMax into Applications. |
| [macOS 13+ · Intel · archived 2.4.0](https://github.com/FORQO/RoadMax-Public/releases/download/v2.4.0/RoadMax-2.4.0-macOS-x64.dmg) | Open the DMG and drag RoadMax into Applications. |

Before updating, back up your work, restore any boards you want to keep from the trash, and quit RoadMax. Boards already in the trash for 30 days or more are removed on launch. For locked projects the check runs when you unlock them.

On a Mac, **About This Mac** shows whether you have an Apple chip or an Intel processor. The Windows executable is unsigned and the Mac builds are distributed without Apple notarization. To update, back up your work and quit the earlier version first. [Latest release and SHA-256 checksums](https://github.com/FORQO/RoadMax-Public/releases/latest)

[![A RoadMax board with project notes, connections and documents](assets/screenshots/2.4.0/en/board-light.webp)](assets/screenshots/2.4.0/en/board-light.webp)

*The board shows “North Quay field survey”, a demonstration project about access along a waterfront, in RoadMax 2.4.0.*

To choose a language, open **Language** (or **Язык**), select **English** or **Русский**, and confirm the restart. **Use system language** follows your system’s preferred languages. RoadMax uses English when none of them is supported.

## Try a board

1. [Download “One Street, Three Photographs” (ZIP)](https://github.com/FORQO/RoadMax-Public/raw/refs/heads/main/examples/one-street-en.zip) and extract the archive. It contains one board with four editable sticky notes for planning a small exhibition.
2. In RoadMax, choose **File → Open RoadMax project…** and select `one-street-en.roadmax` from the archive.
3. Add a photo or PDF next to **Source material**. Write down a detail you noticed and draw an arrow from the note to its source.

## What’s new in Windows 2.5.7

- **Password protection.** Use the ⋮ menu on a project or board to set a password. RoadMax encrypts boards and attachments and creates an encrypted backup. Keep the recovery key separately.
- **Sharper images and steadier zoom.** Zoom in to see details from the original photo or screenshot, including on existing boards. Crops, rotations and annotations stay in place. Grid dots keep their on-screen size as you zoom.
- **Library and templates.** Nested folders are easier to distinguish in the sidebar. Select several projects or boards at once. Eight editable example templates and seven preset sticky-note colors are included.
- **30-day trash.** See the time left to restore each board, or select several boards and confirm permanent deletion. Attachments used by other boards are preserved.

![RoadMax 2.5.7 trash showing the time remaining for each board](assets/screenshots/2.5.7/trash-ru.png)

## Archived 2.4.0 screenshots

| View | Light theme | Dark theme |
| --- | --- | --- |
| Board | [Light](assets/screenshots/2.4.0/en/board-light.webp) | [Dark](assets/screenshots/2.4.0/en/board-dark.webp) |
| Project library | [Light](assets/screenshots/2.4.0/en/library-light.webp) | [Dark](assets/screenshots/2.4.0/en/library-dark.webp) |
| PDF | [Light](assets/screenshots/2.4.0/en/pdf-light.webp) | [Dark](assets/screenshots/2.4.0/en/pdf-dark.webp) |
| Image editor | [Light](assets/screenshots/2.4.0/en/image-light.webp) | [Dark](assets/screenshots/2.4.0/en/image-dark.webp) |
| Spreadsheet | [Light](assets/screenshots/2.4.0/en/sheet-light.webp) | [Dark](assets/screenshots/2.4.0/en/sheet-dark.webp) |
| DOCX | [Light](assets/screenshots/2.4.0/en/docx-light.webp) | [Dark](assets/screenshots/2.4.0/en/docx-dark.webp) |
| PDF quote and source | [Light](assets/screenshots/2.4.0/en/quote-light.webp) | [Dark](assets/screenshots/2.4.0/en/quote-dark.webp) |
| Project folder commands | [Light](assets/screenshots/2.4.0/en/folders-light.webp) | [Dark](assets/screenshots/2.4.0/en/folders-dark.webp) |

[Compare line and dot grids in both themes](assets/screenshots/2.4.0/en/grid.webp). Lines are on the left and dots on the right.

## Archived 2.4.0 example for Mac — follow a quote back to its source

[Try the interactive board on the website](https://roadmax.dskforge.com/#interactive-board) or [download the example project and PDF](https://github.com/FORQO/RoadMax-Public/raw/c14cd882f7a3f6a7f166b4e3315a1a7a7ea2bd24/examples/north-quay-quote-2.4.0.zip). Extract the whole ZIP, keep the `Attachments` folder next to `North Quay field notes.roadmax`, and open the project in RoadMax 2.4.0. The quote about a sign points to page 2 of the field notes.

To share your own board, choose **File → Export interactive HTML…**. Choose the whole board, selected objects or a named area. Tick an attachment only if you want to share its original file. The HTML opens offline in a browser and supports panning, zooming and following a quote to its source card.

## Working with your own files

You can annotate PDFs and images and edit supported XLSX, CSV, TSV and DOCX files. Complex Office documents can open read-only. Scan recognition and linked PDF quotations belong to the archived 2.4.0 release. Selecting text in the PDF viewer requires a text layer. RoadMax keeps original attachments separately from edited versions.

To move a board to another computer, choose **File → Save project to folder…** and copy the entire exported folder, including its attachments. Open the `.roadmax` file on the other computer.

[Official website](https://roadmax.dskforge.com/) · [File support and limitations · Russian](README.md#форматы-и-ограничения) · [Ask a question or report a problem](https://github.com/FORQO/RoadMax-Public/issues/new/choose)
