# A2Works 4.1: User Guide

Designed by José Ricci. Rotterdam, The Netherlands, December 24, 2026.
Code written with Claude.

A2Works is a word processor, a spreadsheet and a database for the Apple IIe,
IIc and IIgs, in the graphical style of the Apple II DeskTop. It opens and
saves AppleWorks 2.0 documents, and texts of the AppleWorks GS word processor.

## What you need

- Apple IIe with 128K (extended 80-column card, double hi-res), Apple IIc, or Apple IIgs.
- An 800K drive, a hard disk, or a card that holds disk images. The 140K disks work with one 5.25-inch drive.
- A mouse is optional. Everything has a keyboard equivalent.

### Color monitors

On a IIgs, and on a IIe or IIc with an RGB card or adapter that has the Video-7
modes, A2Works switches the color off by itself and the picture is black and
white. On a IIe or IIc with a composite color monitor, letters have colored edges,
because programs cannot switch the color off there: use the monochrome button of
the monitor, or turn its color down. In an emulator of a IIe, choose a
monochrome monitor or an RGB card with Video-7 modes.

### Memory

A2Works looks for extra memory when it starts and shows what it found at the
bottom of the start screen.

| Computer | Extra memory | Open at once |
|---|---|---|
| 128K IIe or IIc | None | 1 document |
| IIe or IIc with an AE RamWorks-compatible card | 64K | Up to 3 documents |
| | 128K | Up to 6 documents |
| | 192K | Up to 9 documents |
| | 256K or more | Up to 10 documents |
| IIgs | What the system can give A2Works | Up to 10 documents |

The open documents share the memory, and each one takes what it needs. A
document can use all the memory that is free, less about 20K kept for each of
the other open ones, so there is always room to work on every document. The
number of K free in a document shows how much more it can grow. With
128K, one document can be open at a time, and A2Works tells you if you ask for
a second one.

The typefaces of the word processor need extra memory too: 64K is enough.

With more extra memory, A2Works also reads the disk less often, and Undo can
take back larger changes. When there is room, it keeps the word processor, the
spreadsheet and the database in memory after you first use them, so going from
one kind of document to another needs no disk. What they take is given back when
your documents need it.

A2Works uses the memory of the /RAM disk. If /RAM holds files, A2Works warns
you before it starts, because they would be lost. The empty /RAM disk comes back
when you quit. The IIgs /RAM5 disk is not touched.

## The disks

| Image | Contents |
|---|---|
| A2Works-DeskTop-32MB.hdv | 32 MB hard disk. Starts Apple II DeskTop with all its accessories, A2Works, A2Convert and the samples (in Documents). |
| A2Works-DeskTop-800K.po | Starts Apple II DeskTop, with A2Works, A2Convert and the samples. |
| A2Works-800K.po | Starts A2Works directly. |
| A2Works-140K-1-Writing.po | Start screen and word processor. |
| A2Works-140K-2-Sheet.po | Start screen and spreadsheet. |
| A2Works-140K-3-Data.po | Start screen and database. |
| A2Works-140K-4-Convert.po | A2Convert. |
| A2Works-140K-5-Typefaces.po | For the word processor of disk 1: the typefaces, opening and saving AppleWorks GS and text files, help and Print Screen. |

In ProDOS and DeskTop, the disks with DeskTop are called A2Desktop and the others
A2Works. Use only one disk of each name at a time.

**A2Convert** makes AppleWorks documents from Word 97 (.DOC), Excel 97 (.XLS) and
comma-separated (.CSV) files, and the other way round. Open Convert.System in
DeskTop, or start from disk 4. See A2Convert-1.2.11-Manual.pdf.

The 140K disks all have the same volume name, so you can swap them in one drive
when A2Works asks. The word processor starts from disk 1 and asks for disk 5
when it needs it: "Please insert the disk with the file FONTS" or "with this part
of A2Works". It can then ask for disk 1 again. Keep your documents on a
separate disk, because disks 1, 2 and 3 are almost full. Programs take a little
longer to start from them than from the 800K disks.

**From DeskTop:** open the A2Desktop disk and double-click A2Works.System, or
double-click a document. Open AppleWorks GS documents, such as TYPEFACES, from
A2Works: DeskTop cannot open them. When you quit, you return to DeskTop.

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
| Help: the keys of the program | OA-? |
| Type over, or insert again | OA-E |
| Clear to the end of an entry or line | Control-Y |

**Cursor:** it blinks where the next character goes: in a text, in the line where
you type an entry or a formula, and in the fields of a dialog. It stays still
while you type or move it. The current cell of the spreadsheet does not blink.

**Undo:** Edit > Undo (OA-Z) takes back your last change: a command, an entry, or
what you typed since you last moved the cursor. Choose it again to bring the
change back. It goes back one step, and it still works after you save. If you
change another document, Undo takes back that change instead. Undo keeps
what a change replaces in the free memory, so a large change cannot be undone
when little is free. With 128K, keep documents under about 10K if you want to
be able to undo.

**Windows:** drag the title of a document's window to move it, and the box in its
bottom right corner to change its size. Click the box in the top right corner to
fill the screen, and again to go back to the size before (the first time, about
75% of the screen). Windows stay inside the screen and move
in steps of one character. With extra memory you see your other documents behind
the one in use; click one to bring it to the front. When the
memory is almost full, the windows behind can look empty; the documents are
safe. In the
word processor and the database, a window narrower than the screen has a bar at
the bottom to see the rest of the columns.

**Windows menu:** Move and Size do the same from the keyboard: use the arrows,
then press Return, or Escape to leave the window as it was. Full Size does
the same as the box in the top right corner. Desktop goes to the start screen. When two or
more documents are open, choose one to go to it. New documents are called
Untitled, Untitled 2 and so on until you save them.

**Scroll bars:** click an arrow for one line or the gray track for one screen,
and hold the button to keep moving. Drag the white box to go anywhere. The
cursor stays where it is; the window returns to it when you type. The
spreadsheet also has a bar for the columns. Lists in
dialogs have the same bar.

**Opening and saving:** both windows show the files of a folder; the line that
starts with Prefix says which one. Double-click a folder to open it, or mark it
with the up and down arrows and press Return. Up (or Tab) goes up one folder and
Volumes shows the disks. When you save, type the name below the list, or click a
file to take its name; A2Works asks before it replaces a file. New Folder works in
the same way.

**Night mode:** Night Mode, in the menu with the apple, turns the screen into
white text on black, and back. A check mark shows that it is on. A2Works
remembers it on its disk, and A2Convert follows it. What you print does not
change.

**Language:** A2Works starts in English. Setup > Language, on the start screen,
lists the languages in the LANGUAGES folder, inside the A2WORKS folder of the disk: choose
one, and menus, windows, messages and help change at once. This takes up to half a minute, and A2Works
remembers it. Choose English in the same place to go back. A2Works
comes in English, Dutch, French, German, Italian, Portuguese and Spanish.
Your documents, and what you print, do not change. With 128K, a language other than English
takes 5K to 8K of the memory for documents. The 140K disks have no room for
languages, and A2Convert is in English only. To add a language, see
"Making a language".

**Kinds of file:** the last line of the Save As window chooses the kind; click one or press OA-K.
Plain text makes a TXT file for other programs:

- Word processor: each paragraph is one line, without styles, margins, headers or footers.
- Spreadsheet: each row is one line, with a tab between cells, as you see them.
- Database: each record is one line, with a tab between entries; all the records are written.

The text file is a copy, with .TXT added to its name: the document stays open with its own
name and still has to be saved. Only a new AppleWorks text without a name becomes the text file itself.

**Files from other programs:** when you open a text file, A2Works asks if it is
text for the word processor, a DIF file (for a spreadsheet or a database), a
VisiCalc sheet, or text with database records (one entry on each line, or
separated by tabs).

**Open documents:** the start screen lists them on the right; choose one to return to
it. An asterisk (*) next to a name means that the document has changes that you have
not saved. It goes away when you save it. (GS) after the kind marks the texts that
are AppleWorks GS documents.

**On the start screen:** Disk > List Files (OA-L) lists a folder. Disk > Format a
Disk prepares a new disk and erases everything on it. Setup > Document Folder
chooses where Open looks first. Setup > Printers (OA-P) chooses your printer.

## Word processor

A new text asks for its kind:

| Kind | What it is |
|---|---|
| AppleWorks | The files of AppleWorks 2.0, for every Apple II. One typeface. |
| AppleWorks GS: typefaces, italic | The files of the AppleWorks GS word processor. Six typefaces and italic, as many as you like in one line. |

**Font** has the typefaces: A2Works, New York, Athens, Venice, Toronto and Monaco. Choose
one and type, or select text first. The sample TYPEFACES shows several (on the 140K
disks, it is on disk 5). They need extra memory. With 128K,
a text that has them opens and keeps them, but shows them all as A2Works.

In an AppleWorks document, a typeface or italic shows a message and changes nothing.
To use them, choose File > Save As and mark AppleWorks GS. Save As also makes an AppleWorks
document of an AppleWorks GS one, and asks before typefaces and italic are lost.
A2Works never changes the kind by itself.

AppleWorks GS documents have no markers, pauses, keyboard entries, skipped lines, triple space,
characters or lines per inch, or proportional letters. When you open a document made
with AppleWorks GS, letters get one size and one color, and a typeface that A2Works
does not have shows as another one. A2Works tells you, because saving the document loses them: use
Save As with another name to keep the original.

Text wraps as you type. Bold (OA-B), italic (OA-G), underline (OA-U), superscript (OA-H)
and subscript (OA-J) are in the Style menu, and Plain Text removes them; alignment, spacing, indents and tab stops are in the Paragraph menu.
These and the margins in Page Setup apply from the current paragraph on. The line
at the foot of the window shows the line and column of the cursor, how the
paragraph is aligned, the typeface and the styles at the cursor, and the free memory.
There, B is bold, I italic, U underline, ^ superscript and v subscript.

To select text, drag over it; above or below the window the text scrolls. Or
click where it starts, hold Shift and click where it ends. Shift and the arrows
select too. Where Shift does nothing, use Open Apple-click or OA-K. What you type
replaces the selected text; if that was a mistake, press OA-Z. After a typeface
or a style, the text stays selected, so that you can apply another one.

- **Show Formatting (OA-Y)** shows the formatting lines, which you can then delete.
- **Header and Footer** open an area. What you type there prints on every page.
- **Page Number** and **Date** (Style menu) insert values that are filled in when printing.
- **Keep Together** marks lines that must not be split between pages.
- **Find (OA-F)** looks for text, a marker (Page > Set Marker), a page, or a formatting command.
- **Tab Stops (OA-T)** takes their places, such as `10 25 40`, or one number for a stop every so many characters.
- **Show Page Breaks** (Print menu) shows where each page ends.
- **Pause Here** and **Pause Each Page** stop the printer. **Keyboard Entry** (Style menu) asks for a text when you print.
- **Page Setup** (Page menu) sets the margins and the paper; US Letter and A4 fill in its size. Go to the start of the text first to set the whole document. New texts have margins of 1 inch on all four sides.
- **Page Setup** also chooses proportional letters, for printers that have them.
- **Sticky Space** (OA-Space) keeps two words on one line.
- **Print Merge** (Print menu) prints one copy for each record in a database. Mark the places with Merge Field (OA-M). Try LETTER with PEOPLE.
- Plain text (TXT) files can be opened. To save plain text, choose File > Save As and mark Plain text.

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

To select a block, drag from its first cell to the last one; past the edge of the
window the sheet scrolls. Or click the first cell and then Shift-click the last
one, or hold Shift and press the arrows. Click or drag on the row numbers or the
column letters for whole rows or columns, and click the corner between them for
the whole sheet. The active cell, where you started, is the one that is not
inverted: what you type goes there. The selection stays after a command. A click
or an arrow without Shift ends it. The Shift key works for this on a IIgs, on a Platinum IIe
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
| Other window | OA-J |

**Copying and moving:** select the cells, press OA-C (copy) or OA-X (move), go to
the cell for the top left corner and press OA-V. Dotted lines above and below show
what will be pasted. You can paste a copy as often as you like. Return also pastes,
and takes the lines away; Escape only takes them away. To fill several cells, copy
one, select the others and paste. A block repeats itself if you select two or more
times its rows or columns.

Cells that you cut stay in their place until you paste them. If you change
something else before that, or paste in another document, the cells are copied and
not moved.

When you copy and paste formulas, their cell references are adjusted to the new
place. If you cut them instead, they keep pointing at the same cells, and the
formulas that use the cells you moved follow them. Number formats apply to cells
that hold something.

**Protection:** the cell format says if a cell takes everything, only labels,
only values, or nothing. Format > Standard turns protection off and on for the
whole sheet.

**Two windows:** View > Split Side by Side or Split Top and Bottom shows two parts
of the sheet. OA-J goes to the other one. Scroll Together moves both.

**Order of calculation:** Calculate > By Rows or By Columns.

## Database

A new database starts with its list of categories (up to 30). Type each name,
press Return after each one, and press Escape when done. Then use OA-I to insert
records. There is room for 7,200 records with extra memory and 350 with 128K, if they fit in the free memory.

- **OA-Y** switches between the table and one record at a time.
- **Dates and times:** when a category name contains "Date" or "Time", entries such as 12/25/87 are stored as dates, sort correctly and print as 25 Dec 87.
- **OA-'** copies the entry from the record above.
- **OA-A** sorts by the current category. Sort by the least important category first to sort by several.
- **OA-R** chooses which records to show, with up to three rules joined with And or Or. Through takes a range.
- **Categories (OA-G)** adds, inserts (OA-I), renames and removes categories.
- **Arrange Form** (Layout menu) moves the entries of the single-record view with the arrows. Tab goes to the next one.
- **Use as Standard Values** makes new records start as a copy of the current one.

**Reports:** a database keeps up to 8. New Table (OA-T) prints columns, with
totals (T), numbers aligned right (J), subtotals by group (G) and up to three
calculated columns (F). R chooses the records of the report, and O its options:
title, only the totals of groups, a new page for each group, and page setup, with US Letter and A4. In its formula,
the letters stand for categories and work runs from left to right, as in `D*2`.
New Labels prints one block per record; each entry has a line and a column. Copy
starts a report from another one. OA-P then lists the reports. New table reports, like
new spreadsheets, have margins of 1 inch on all four sides; Page Setup changes them.

## Moving data between documents

| From | To | How |
|---|---|---|
| Spreadsheet | Word processor | Edit > Copy as Text, then paste |
| Spreadsheet | Database | Edit > Copy for Database, then paste |
| Database | Word processor or spreadsheet | Edit > Copy as Text, then paste |

In a spreadsheet, cells copied with Copy as Text or Copy for Database are pasted as
cells, like those of Copy.

The clipboard survives closing a document. It holds up to 31K, or
as much as fits in the free memory.

## Printing

OA-P asks where to print: your printer, the clipboard, the
screen, a DIF file (spreadsheet and database) or a text file with
each entry on a line (database). Space stops for a moment, Escape cancels.

**Typefaces on paper:** on an Epson or an ImageWriter, lines with typefaces or italic print as
graphics, as you see them. This is slower than text. Mark **Draft** in the print window to
print everything as text, faster, with the letters of the printer: typefaces are lost, and
bold, underline, superscript and subscript stay, and italic too on an Epson. Lines can then be
longer or shorter than on the screen. On other printers the
document always prints as text.

Choose your printer once, with Setup > Printers on the start screen: mark it and press
Return. An asterisk (*) shows which one is in use; all of A2Works prints on it. To change
the settings of a printer, mark it and choose Edit (or press E, or double-click it). Each
has a name, slot, type (Epson, ImageWriter, plain text or your own codes), line
feeds, and a stop after each page. On a IIc the printer port is slot 1. File >
Print Screen prints a picture of the screen at once, on an Epson or an ImageWriter.

## Making a language

A language is a plain text file in the folder A2WORKS/LANGUAGES. Copy ENGLISH to a file with the
name of your language, open it in a text editor, and change what follows each `=`.
Then choose it in Setup > Language; choose it again after each change.

- Leave the number and the `=` as they are. A text that is missing or empty shows in English, so you can do a part and go on another day.
- `\n` starts a new line, and `\_` is a space at the start or end of a text. Keep them where the English has them.
- Accents go before their letter: `\'a` `` \`a `` `\^a` `\"a` `\~n` `\,c` `\oa` `\/o`. `\?` and `\!` are the opening signs of Spanish. A language can have up to 20 different letters with accents.
- Keep each text about as long as the English one.
- `\ss` is the German ß.
- The line `Language:` at the start has the name for the list, in English.
- The other files in the folder, such as ESPANOL and DEUTSCH, are complete examples.

## Limits

- The size of a document depends on the free memory: about 20K with 128K, and much more with extra memory. If a file does not fit, A2Works opens the beginning as a new document with no name, so the file on disk is not changed.
- With extra memory, a spreadsheet has up to 999 rows and 127 columns, and a database up to 7,200 records. With 128K, a database has up to 350 records.
- Print Merge works with databases of up to about 190K.
- A text or spreadsheet larger than the memory of AppleWorks may open in A2Works only. Save a document that you also use in AppleWorks at a size it can open.
- The first time you go to the end of a very long text, A2Works counts its lines. At normal speed this takes about 10 seconds for each 100K. After that it is quick.
- Quick File documents cannot be opened directly. Save them first as text (ASCII) or DIF files, or open and save them with AppleWorks.
- If a printer does not print bold, underline or sizes correctly, compare its manual with the codes in Setup > Printers.
- A2Convert does not read AppleWorks GS documents. Save them first as AppleWorks documents.
- Keep a second copy of important documents on another disk.
