# A2Works

A word processor, a spreadsheet and a database for the Apple IIe, IIc and IIgs, in the graphical style of the Apple II DeskTop. A2Works covers the work of AppleWorks 2.0 and opens and saves the same document files. It is an original program.

![Three documents open at once: a letter, a database and a spreadsheet](docs/three-windows.png)

Designed by José Ricci, Rotterdam, The Netherlands. Code written with Claude.

## Download

Every version is on the [Releases](../../releases) page, with what changed in it. Get the [latest one](../../releases/latest):

- `A2Works-X.Y-disks.zip`: the disk images, the guide and the manuals.
- `A2Works-X.Y-Manual.pdf`: how to install and use A2Works.
- `A2Convert-X.Y-Manual.pdf`: how to use A2Convert (from version 2.5).

## What you need

- An Apple IIe with 128K (extended 80-column card and double hi-res), an Apple IIc or an Apple IIgs.
- An 800K drive, a hard disk, or a card that holds disk images. The 140K disks work with one 5.25-inch drive.
- A mouse is optional.

A2Works finds and uses RamWorks-compatible memory cards in the IIe and IIc, and the extra memory of the IIgs. With 128K one document can be open at a time; with 256K or more of extra memory, up to 10.

| Disk image | Contents |
| --- | --- |
| `A2Works-DeskTop-32MB.hdv` | Hard disk with Apple II DeskTop, A2Works, A2Convert and sample documents |
| `A2Works-DeskTop-800K.po` | Apple II DeskTop, A2Works, A2Convert and sample documents |
| `A2Works-800K.po` | Starts A2Works directly |
| `A2Works-140K-1-Writing.po` | Start screen and word processor |
| `A2Works-140K-2-Sheet.po` | Start screen and spreadsheet |
| `A2Works-140K-3-Data.po` | Start screen and database |
| `A2Works-140K-4-Convert.po` | A2Convert |

The hard disk image and the A2Convert disk come with version 2.5 and later.

| Word processor | Spreadsheet | Database |
| --- | --- | --- |
| ![Word processor](docs/word-processor.png) | ![Spreadsheet](docs/spreadsheet.png) | ![Database](docs/database.png) |

## Languages

Since version 3.0, the menus, windows, messages and help can be in English, Dutch, French, German, Italian, Portuguese or Spanish. Choose the language with Setup > Language on the start screen. Each language is a plain text file, which you can correct with a text editor, or use to add another one. The 140K disks and A2Convert are in English only.

## A2Convert

A2Convert comes with A2Works. It converts Word 97 (.doc), Excel 97 (.xls) and comma-separated (.csv) files to AppleWorks documents, and the other way round.

## Status

A2Works still has rough edges. It has been tested on a real Apple IIgs (ROM 01, with a 3 MB memory expansion) and in emulators of the IIe and the IIgs. It has not yet been tested on a real IIe, on a IIc, or by exchanging files with the original AppleWorks. Work on copies of your documents. Suggestions and error reports are welcome in [Issues](../../issues).

## More

- [GUIDE.md](GUIDE.md): short user guide.
- [CHANGELOG.md](CHANGELOG.md): what changed in every version.

## Terms of use

A2Works and A2Convert are free for personal use. Commercial use is not allowed. See [LICENSE.txt](LICENSE.txt).

The disk images also contain software by others, which these terms do not cover:

- The graphical toolkit and, on the disks called A2Desktop, the DeskTop programs, from the [Apple II DeskTop](https://github.com/a2stuff/a2d) project.
- ProDOS 8, which is based on Apple's ProDOS.

AppleWorks and Apple are trademarks of their owners. A2Works is not related to them.
