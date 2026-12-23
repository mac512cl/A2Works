# A2Works 1.0.9: User Guide

A2Works is a word processor, a spreadsheet and a database for the Apple IIe,
IIc and IIgs, in the graphical style of the Apple II DeskTop. It covers the
work people did with AppleWorks 2.0 and reads and writes the same document
files. It is an original program, not a version of AppleWorks.

## What you need

- Apple IIe with 128K (extended 80-column card, double hi-res), Apple IIc, or Apple IIgs.
- An 800K drive, a hard disk, or a card that holds disk images. The three 140K disks work with one 5.25-inch drive.
- A mouse is optional. Everything has a keyboard equivalent.

### Memory

A2Works looks for extra memory when it starts and shows what it found at the
bottom of the start screen.

| Computer | Memory it uses | Open at once | Document size |
|---|---|---|---|
| 128K IIe or IIc | Built-in 128K | 1 document | About 25K |
| IIe or IIc with an AE RamWorks-compatible card | Each 64K bank of the card | Up to 10 documents | About 60K |
| IIgs | 64K blocks from the Memory Manager | Up to 10 documents | About 60K |

With three or more extra banks, one bank keeps parts of the program in memory,
so A2Works reads the disk much less. With 384K or more, another bank holds what
Undo needs.

A2Works uses the memory of the /RAM disk. If /RAM holds files, A2Works warns
you before it starts, because they would be lost. The empty /RAM disk comes back
when you quit. The IIgs /RAM5 disk is not touched.

## The disks

| Image | Contents |
|---|---|
| A2Works-DeskTop-800K.po | Starts Apple II DeskTop, with A2Works and the samples. |
| A2Works-800K.po | Starts A2Works directly. |
| A2Works-140K-1-Writing.po | Start screen and word processor. |
| A2Works-140K-2-Sheet.po | Start screen and spreadsheet. |
| A2Works-140K-3-Data.po | Start screen and database. |

In ProDOS and DeskTop, the disk with DeskTop is called A2Desktop and the others
are called A2Works, so the two 800K disks can be used at the same time.

The 140K disks all have the same volume name, so you can swap them in one drive
when A2Works asks. Keep your documents on a separate disk; disks 2 and 3 are
almost full.

**From DeskTop:** open the A2Desktop disk and double-click A2Works.System, or
double-click a document. When you quit, you return to DeskTop.

**On a hard disk:** copy A2WORKS.SYSTEM and the A2WORKS folder to the same
folder. To open documents by double-clicking, also copy A2WORKS.SYSTEM to the
Extras folder next to them, under the name AWLaunch.system. It replaces
DeskTop's own AppleWorks launcher, so keep a copy of that one.

## The basics

"OA" is the Open Apple key (Command on a IIgs).

- **Menus:** use the mouse, or press Escape and then the arrows and Return. The menus show the OA shortcuts.
- **Selecting:** drag with the mouse, or press OA-K, move with the arrows, and choose a command. OA-K again stops selecting.
- **Dialogs:** Tab or the arrows move, Space picks, Return accepts, Escape cancels. The first character you type replaces what a field held.

| Everywhere | Key |
|---|---|
| New document (asks which kind) | OA-N |
| Open, Close | OA-O, OA-W |
| Save, Print | OA-S, OA-P |
| Start screen (documents stay open with extra memory) | OA-D |
| Quit | OA-Q |
| Cut, Copy, Paste | OA-X, OA-C, OA-V |
| Find | OA-F |
| Beginning, end, places between | OA-1, OA-9, OA-2 to OA-8 |
| Undo, and again to redo | OA-Z |
| Screen up, screen down | OA-Up, OA-Down |

**Undo:** Edit > Undo (OA-Z) takes back your last change: a command, an entry, or
what you typed since you last moved the cursor. Choose it again to bring the
change back. It goes back one step, and it still works after you save. If you
change another document, Undo takes back that change instead. With less than
384K of extra memory, a change to more than about 10K of a document cannot be
undone.

**Windows menu:** it appears at the end of the menu bar when two or more
documents are open. Choose Desktop (the start screen) or a document to go to
it. New documents are called Untitled, Untitled 2 and so on until you save them.

**Scroll bars:** click an arrow for one line or the gray track for one screen,
and hold the button to keep moving. Drag the white box to go anywhere. The
cursor stays where it is; the window returns to it when you type. The
spreadsheet also has a bar for the columns. In file lists, double-click a name
to open it.

## Word processor

Text wraps as you type. Bold, underline, superscript and subscript are in the
Style menu; alignment, spacing, indents and tab stops are in the Paragraph menu.
These and the margins in Page Setup apply from the current paragraph on.

- **Show Formatting (OA-Y)** shows the formatting lines, which you can then delete.
- **Header and Footer** open an area. What you type there prints on every page.
- **Page Number** and **Date** (Style menu) insert values that are filled in when printing.
- **Keep Together** marks lines that must not be split between pages.
- **Print Merge** prints one copy for each record in a database. Mark the places with Merge Field (OA-M). Try LETTER with PEOPLE.
- Plain text (TXT) files can be opened. To save plain text, print to "Text file on disk".

## Spreadsheet

There are 127 columns and 999 rows. Type a number, a formula or text. To enter
text that starts like a number, type a quotation mark first. `\-` fills a cell
with dashes. Start a formula with +, -, ( , a digit or @. While you type a
formula, after an operator, the arrows or the mouse point at cells.

To change what a cell holds, click its text in the line above the sheet, or
press OA-U. The cursor goes where you click. Left and Right move it, Up goes to
the start and Down to the end. Return accepts and Escape cancels. While you
type a new formula, Left and Right also move the cursor, unless they are
pointing at a cell; then click in the formula or press OA-U.

To select a block, click its first cell and then Shift-click the last one, or
hold Shift and press the arrows. An arrow without Shift ends a selection made
with the arrows. Programs can read the Shift key on a IIgs, on a Platinum IIe
(with numeric keypad) and on a IIe with the shift key modification. On other
IIe computers and on the IIc, Open Apple-click the last cell, or use OA-K.

Operators: `+ - * / ^` and `< > = <= >= <>`. Ranges use three dots: `A1...A9`.

Functions: @ABS @AND @AVG @CHOOSE @COUNT @ERROR @IF @INT @ISERROR @ISNA @LOOKUP
@MAX @MIN @NA @NPV @OR @ROUND @SQRT @SUM

| Command | Key |
|---|---|
| Edit the cell | OA-U |
| Go to a cell | OA-G |
| Clear | OA-B |
| Insert rows | OA-I |
| Column width | OA-L |
| Sort rows by the current column | OA-A |
| Cell format | OA-M |
| Keep titles in view | OA-T |
| Show formulas | OA-Y |
| Calculate now | OA-R |

When you copy and paste formulas, their cell references are adjusted to the new
place. If you cut them instead, they keep pointing at the same cells. Cell
formats apply to cells that hold something. To protect cells, mark
them as Protected in the cell format, then turn on "Protection in use" in
Format > Standard.

## Database

A new database starts with its list of categories (up to 30). Type each name,
press Return after each one, and press Escape when done. Then use OA-I to insert
records. There is room for 1,500 records with extra memory and 350 with 128K, if they are short enough to fit.

- **OA-Y** switches between the table and one record at a time.
- **Dates and times:** when a category name contains "Date" or "Time", entries such as 12/25/87 are stored as dates, sort correctly and print as 25 Dec 87.
- **OA-'** copies the entry from the record above.
- **OA-A** sorts by the current category. Sort by the least important category first to sort by several.
- **OA-R** chooses which records to show, with up to three rules.
- **Categories (OA-G)** adds, renames and removes categories.
- **Use as Standard Values** makes new records start as a copy of the current one.

**Reports:** a database keeps up to 8. New Table (OA-T) prints columns, with
totals (T), subtotals by group (G) and one calculated column (F). In its formula,
the letters stand for categories and work runs from left to right, as in `D*2`.
New Labels prints one block per record. OA-P then lists the reports.

## Moving data between documents

| From | To | How |
|---|---|---|
| Spreadsheet | Word processor | Edit > Copy as Text, then paste |
| Spreadsheet | Database | Edit > Copy for Database, then paste |
| Database | Word processor or spreadsheet | Edit > Copy as Text, then paste |

The clipboard survives closing a document. It holds 28K with extra memory and
2.5K with 128K.

## Printing

Choose the slot and the printer type: plain text, Epson/ESC-P, or ImageWriter.
On a IIc the printer port is slot 1. A2Works remembers the choice until you quit.

## Differences from AppleWorks 2.0

- The spreadsheet has no split window and no choice of recalculation order.
- The single-record view of the database lists the categories in order; you cannot move them around the screen.
- There is no spelling checker, just as in AppleWorks 2.0.
- Files use the AppleWorks 2.0 formats, checked against their published descriptions and by saving and reopening them in A2Works. They have not yet been tested in AppleWorks itself, so work on copies of important files.
