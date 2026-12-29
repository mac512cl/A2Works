# A2Works

A word processor, a spreadsheet and a database for the Apple IIe, IIc and IIgs, in the graphical style of the Apple II DeskTop. A2Works covers the work of AppleWorks 2.0 and opens and saves the same document files. Its word processor also opens and saves documents of the AppleWorks GS word processor, with several typefaces. It is an original program.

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
| `A2Works-140K-5-Typefaces.po` | More of the word processor: typefaces, AppleWorks GS and text files, help and Print Screen |

The hard disk image and the A2Convert disk come with version 2.5 and later, and the fifth 140K disk with version 4.0.

| Word processor | Spreadsheet | Database |
| --- | --- | --- |
| ![Word processor](docs/word-processor.png) | ![Spreadsheet](docs/spreadsheet.png) | ![Database](docs/database.png) |

## Typefaces and printing

Since version 4.0, the word processor has six typefaces (A2Works, New York, Athens, Venice, Toronto and Monaco) and italic, as many as you like in one line. They need 64K or more of extra memory.

![A text with several typefaces](docs/typefaces.png)

- **Two kinds of text:** AppleWorks documents, with one typeface, for every Apple II; and AppleWorks GS documents, with typefaces and italic. Save As turns one kind into the other.
- **On paper:** an Epson or an ImageWriter prints the lines with typefaces or italic as graphics. Draft prints everything as text, faster, with the styles that the printer has.
- **One printer:** you choose it once, in Setup > Printers on the start screen.

## Spreadsheet and plain text

Since version 4.1:

- **Copy and paste:** in the spreadsheet, selecting, copying and pasting work much as they do in Microsoft Excel. The selection stays after a command, dotted lines mark what you copied, and pasting over a larger selection repeats it.
- **Plain text:** Save As can save a text, a spreadsheet or a database as a plain text file, with one line for each paragraph, row or record.

## Languages

Since version 3.0, the menus, windows, messages and help can be in English, Dutch, French, German, Italian, Portuguese or Spanish. Choose the language with Setup > Language on the start screen. Each language is a plain text file, which you can correct with a text editor, or use to add another one. The 140K disks and A2Convert are in English only.

## A2Convert

A2Convert comes with A2Works. It converts Word 97 (.doc), Excel 97 (.xls) and comma-separated (.csv) files to AppleWorks documents, and the other way round.

## Status

A2Works still has rough edges. It has been tested on a real Apple IIgs (ROM 01, with a 3 MB memory expansion) and in emulators of the IIe and the IIgs. It has not yet been tested on a real IIe, on a IIc, or by exchanging files with the original AppleWorks or AppleWorks GS. Work on copies of your documents. Suggestions and error reports are welcome in [Issues](../../issues).

## More

- [GUIDE.md](GUIDE.md): short user guide.
- [CHANGELOG.md](CHANGELOG.md): what changed in every version.

## Terms of use

A2Works and A2Convert are free for personal use. Commercial use is not allowed. See [LICENSE.txt](LICENSE.txt).

The disk images also contain software by others, which these terms do not cover:

- The graphical toolkit and, on the disks called A2Desktop, the DeskTop programs, from the [Apple II DeskTop](https://github.com/a2stuff/a2d) project.
- ProDOS 8, which is based on Apple's ProDOS.
- The typefaces New York, Athens, Venice, Toronto and Monaco, which are Apple's designs and come from the Apple II DeskTop project.

AppleWorks and Apple are trademarks of their owners. A2Works is not related to them.
