# Changelog

## Software v4.1 – 2026-12-29

- Changed: in the spreadsheet, selecting, copying and pasting work much as they do in Microsoft Excel. The points that follow, up to Save As, are about the spreadsheet.
- Changed: the selection stays after Copy, Cut, a format, a column width, a sort and the other commands. Before, only the last cell stayed marked. A click or an arrow without Shift ends it.
- Changed: the cell where you start a selection is the active one. It is shown without inverting, the line above the sheet shows what it holds, and what you type goes there.
- New: dotted lines above and below the cells that you copied or cut. Return pastes and takes them away, and Escape only takes them away.
- New: the cells that you paste are selected, and you can paste the same copy again in other places.
- New: pasting over a larger selection repeats what you copied. One cell fills the whole selection, and a block repeats itself if the selection is two or more times its rows or columns.
- Changed: cells that you cut stay in their place until you paste them. Then they move, and the formulas that use them follow them.
- Fixed: cells copied with Copy as Text and pasted in a sheet went all into the first column. Now the whole block is pasted, with its rows and columns. The same is true of Copy for Database.
- New: dragging past the edge of the window scrolls the sheet and goes on selecting. Dragging along the row numbers or the column letters selects several, and the corner between them selects the whole sheet.
- New: a click with Shift or Open Apple extends the selection.
- New: Save As has a kind of file, Plain text, in the word processor, the spreadsheet and the database. It makes a TXT file with one line for each paragraph, row or record, and tabs between cells or entries. The document itself does not change.
- Changed: in the word processor, the kind of document (AppleWorks or AppleWorks GS) is now chosen in the Save As window, not in a second one.
- Changed: the print windows no longer have "Text file on disk". Save As takes its place.
- Fixed: with 128K and the 140K disk 1, opening a text such as LETTER could show "The document is too long for the available memory" and nothing else. This was in version 4.0 too.
- The seven languages have the new texts.
- A2Convert is still 1.2.11.

## Software v4.0 – 2026-12-28

- New: typefaces in the word processor. The Font menu has six: A2Works, New York, Athens, Venice, Toronto and Monaco. A line can have several. They need extra memory (64K or more).
- New: Italic (Open Apple-G) and Plain Text in the Style menu. Superscript and subscript show on the screen.
- New: texts with typefaces or italic are AppleWorks GS word processor documents. A new text asks which kind you want, AppleWorks or AppleWorks GS, and Save As turns one into the other. In an AppleWorks document, choosing a typeface or italic shows a message.
- New: documents made with AppleWorks GS can be opened. Letter sizes, colors and typefaces that A2Works does not have are lost when you save them, and A2Works says so.
- New: on an Epson or an ImageWriter, lines with typefaces or italic print as graphics. Draft, in the print window, prints everything as text, with the styles that the printer has in text mode.
- New: the list of open documents on the start screen shows (GS) after the kind of the texts that are AppleWorks GS documents.
- New: the sample document TYPEFACES, on the disks with samples and on the 140K disk 5.
- New: the foot of the window shows the typeface and the styles at the cursor.
- Changed: typing, or pressing Return, with text selected replaces it. The text stays selected after a style command.
- Changed: the cursor in the word processor is a thin line between two letters.
- Changed: there are five 140K disks. The new one, disk 5, has the typefaces and other parts of the word processor. The word processor of disk 1 asks for it.
- Changed: when the disk of a document is not in the drive, you can insert it and try again. Before, you had to choose the document again.
- Fixed: copying the beginning of a text and pasting it in the middle of a line put its margins there as strange characters. This was in earlier versions too.
- Changed: you choose your printer once, in Setup > Printers on the start screen. The print windows show only that one, and Print Screen prints on it without asking.
- Changed: new spreadsheets and new table reports have margins of 1 inch on all four sides, as new texts do. Labels keep 0. Documents that you have already saved do not change.
- New: a message when a table report is wider than the space between the margins.
- Fixed: Print Screen prints the whole picture. Before, the first strip came out as letters on an ImageWriter, and the part of the text behind the print window could be missing. The menu bar is printed with no menu lit.
- Changed: pictures and typefaces print correctly on an Epson with a parallel card that passes only 7 bits or takes control codes for itself, such as the Apple Parallel Interface Card.
- The seven languages have the new texts.
- A2Convert is now 1.2.11. Spreadsheets that it makes from Excel files have margins of 1 inch. It does not read AppleWorks GS documents.

## Software v3.0 – 2026-12-27

- New: languages. Setup > Language, on the start screen, changes menus, windows, messages and help at once. A2Works comes in English, Dutch, French, German, Italian, Portuguese and Spanish. It starts in English and remembers your choice. The list shows the names of the languages in the one that is in use.
- New: a language is one plain text file in the folder A2WORKS/LANGUAGES, which you can write or correct with a text editor. The manual has a chapter about it. Letters with accents, and the German ß, are shown on the screen.
- Documents, their files and what you print do not change with the language.
- Changed: typing in the word processor is about four times faster, and letters typed while the screen is drawn are kept. Before, fast typing lost letters.
- Changed: the About window says A2Works, with the version at the bottom. A2Convert does the same.
- With 128K, a language other than English takes 5K to 8K of the memory for documents. The 140K disks have no room for languages and stay in English. A2Convert is in English only.
- Changed: the 140K disks 1, 2 and 3 have less free space than before. Keep your documents on another disk.
- Fixed: the question before replacing the rules of a report showed the characters \n instead of starting a new line.
- A2Convert is now 1.2.10. Only its About window has changed.

## Software v2.16 – 2026-12-27

- Changed: Save As has the list of the folder and the name in the same window. You open another folder in the list, without a second window. New Folder, printing to a file and A2Convert use the same window.
- New: Open, Save As and the other lists have a complete scroll bar, with a box that you can drag.
- New: Prefix: before the current folder, in Open and in Save As. If the path is long, its end is what shows.
- A2Convert is now 1.2.9, with the same changes.

## Software v2.15 – 2026-12-26

- New: Page Setup has the buttons US Letter and A4, which fill in the paper size, in the word processor, the spreadsheet and the database reports.
- Changed: a new text starts with margins of 1 inch on all four sides (before, 0 at the top and 2 at the bottom). Existing files print as before.
- A2Convert is now 1.2.8, with no change in how it works.

## Software v2.14.2 – 2026-12-26

- Changed: Setup > Printers has a button Edit, which opens the marked printer (E and a double click do the same). OK and Return now close the list. The list of printer codes works the same way.
- A2Convert is now 1.2.7, with no change in how it works.

## Software v2.14.1 – 2026-12-26

- Fixed: printing on an Apple IIe with a Super Serial Card stopped with "The printer is not ready" and nothing was printed. This also affected Print Screen and could affect other interface cards.
- A2Convert is now 1.2.6, with the same change underneath and none in how it works.

## Software v2.14 – 2026-12-26

- Changed: selecting text in the word processor is about three times faster, with Shift and the arrow keys, with Mark and with the mouse: only the characters and lines that change are drawn. Moving the cursor up and down is faster too.
- Fixed: joining two paragraphs with Delete near the end of a short document could leave lines repeated on the screen and the cursor in the wrong one. The document itself was right.
- A2Convert has not changed (1.2.5).

## Software v2.13 – 2026-12-26

- Changed: when a window changes its size, what it shows stays on the screen: only the rows and columns that are new are drawn. With the parts of the program that are now loaded once, sizing and moving a window take between a seventh and a third less time than in 2.12.1.
- Fixed: Sort in the spreadsheet stopped the program when all the selected rows were empty and below the last one in use. Now it asks for the rows to sort.
- A2Convert is now 1.2.5, with the same changes underneath and none in how it works.

## Software v2.12.1 – 2026-12-26

- Fixed: while a page printed to the screen waited for a key, the text cursor of the document could go on blinking over it.
- A2Convert is now 1.2.4, with the same changes underneath and none in how it works.

## Software v2.12 – 2026-12-26

- Changed: windows are drawn by parts. A window that is moved is copied as it is, and only the place it leaves is drawn again. One that changes size keeps what is around it. Going to another document leaves the other windows and the desktop as they are. Moving and sizing take a quarter to a half of the time they took. Going to another document takes about a third less, and about a tenth less between full-screen documents of different kinds.
- Fixed: with a smaller window in front of others, printing could say that there is no printer card.
- Fixed: typing after selecting text left the text shown as selected.
- Fixed: in the database, bits of an entry could stay on the screen next to the names of the categories.
- A2Convert is now 1.2.3, with the same changes underneath and none in how it works.

## Software v2.11 – 2026-12-26

- New: with extra memory, A2Works keeps the word processor, the spreadsheet, the database and the start screen in memory after you first use them. Going from one kind of document to another then needs no disk, and with 140K disks no change of disk. What they take is given back when documents need it: the number of K free is lower than before because of it. With 128K nothing changes.
- Changed: going to another document draws less, so it is also faster by itself.
- Fixed: when a text began with formatting, such as a centered or bold title, its first letter was not drawn under the cursor. The same happened next to formatting in the middle of a text.
- Fixed: Style > Keyboard Entry asked for the text, but did not print it.
- Fixed: A2Works could stop after Print Merge was canceled.
- A2Convert is now 1.2.2, with the same changes underneath and none in how it works.

## Software v2.10.1 – 2026-12-26

- Changed: the About windows of A2Works and A2Convert (now 1.2.1) no longer name the Apple II DeskTop project. Nothing else changes in the programs.

## Software v2.10 – 2026-12-26

- New: the text cursor blinks, about once a second: in the word processor, in the line where an entry or a formula is typed, in the entries of the database and in the fields of dialogs, also in A2Convert (now 1.2). It stays still while typing or moving. The cell marker of the spreadsheet does not blink.
- Documents have the same memory as before, and typing takes the same time (58 and 60 ms per key in the word processor, 16 and 16 in the spreadsheet).
- On a IIc and a IIc Plus the pace is set by counting, because the machine does not tell the time without interrupts: with an accelerator it blinks faster.
- Checked in emulators of the IIe and the IIgs: all kinds of fields, menus and dialogs over the cursor, the mouse pointer on it, selections, night mode, 128K. Same screens, files and printouts as 2.9.1 in 62 scripts and 40 random sessions with the cursor still. Not tested: real machines and a real IIc.

## Software v2.9.1 – 2026-12-26

- Changed: A2Works and A2Convert (now 1.1.1) switch the color off, so that the picture is black and white on color monitors: on the IIgs (RGB and composite), and on the IIe or IIc with an RGB card or adapter that has the Video-7 modes, or with a Le Chat Mauve Eve. Quitting switches it on again.
- With the composite output of a IIe or IIc the color stays: the machine always sends it with graphics. The manual says what can be done.
- Checked in an emulator of the IIgs and of the IIe with Video-7 modes, at the start, in the programs and after quitting. Not tested: Le Chat Mauve Eve, IIc, real machines.

## Software v2.9 – 2026-12-26

- New: Night Mode, in the menu with the apple, inverts the whole screen: documents, menus, windows and the pointer. Normal video is the default. The choice is kept in the file SETTINGS and used at the next start.
- New: A2Convert, now 1.1, has the same choice and shares it with A2Works.
- Print Screen always prints black on white.
- Checked: over 600 screens in the IIe emulator are the exact opposite in night mode; 100 random sessions give the same screens as 2.8 in normal video; a short check in the IIgs emulator.

## Software v2.8 – 2026-12-26

- Changed: the letters of the documents are now as thin as those of the Apple II in 80 columns, 7 pixels wide and 8 high. They were drawn for A2Works. The lines keep their distance, so that underlined text has room.
- The same letters are used in the lists, the boxes to type in and A2Convert, which is now 1.0.3. Menus and the labels of dialogs have not changed.
- Checked: all the screens of the two manuals in the IIe emulator, and the word processor in the IIgs emulator.

## Software v2.7.1 – 2026-12-26

- A2Convert is now 1.0.2. A2Works itself has not changed since 2.7.
- Fixed: the dialog that A2Convert shows during a conversion was not drawn well: its corners were open and the bar had thick ends and a gap around the black part.
- Fixed: the bar did not follow the work. It now counts all the parts of each conversion, grows as the time goes by, and reaches the end when the file is complete.
- Changed: conversions are faster, most of all from AppleWorks documents and spreadsheets to Office 97. The files that come out are the same.
- Changed: when the conversion ends, the dialog says One moment... while A2Convert comes back.
- Checked: 928 files give exactly the same result as with 1.0.1; about 100 of them also in the IIe emulator, with 128K of memory and more; one in the IIgs emulator.

## Software v2.7 – 2026-12-25

- Changed: in the word processor the line with the information is now at the foot of the window, and it also shows how the paragraph with the cursor is aligned: Align left, Center, Align right or Justify.
- New: in the word processor, a click with Shift held selects from the cursor to the click. Open Apple and a click does the same on computers where Shift cannot be read. Shift and the arrows select too, as in the spreadsheet.
- New: when text is selected by dragging, the text scrolls if the pointer goes above or below the window.
- Fixed: after Escape ended a selection, the information went on saying Selecting.
- A2Convert is still 1.0.1.
- Checked: in the IIe emulator with 128K and with extra memory, and in the IIgs emulator, with whole and small windows. Compared with 2.6 in 28 random sessions: apart from the new line, the documents look the same.

## Software v2.6 – 2026-12-24

- New: a box in the top right corner of the document windows. Click it to fill the screen, and again to go back to the place and size before. The first time, a window that has always filled the screen gets about 75% of it.
- Changed: Windows > Full Size does the same as the new box, for use without a mouse.
- The manuals have new pictures. A2Convert is still 1.0.1.
- Checked: the box in the three programs in the IIe emulator, with 128K and with extra memory, with several documents, split sheets, scrolled documents and Undo, and in the IIgs emulator. Compared with 2.5.1 in 21 random sessions: outside the title of the window, the screens are the same.

## Software v2.5.1 – 2026-12-24

- New: the About window of A2Works and of A2Convert (now 1.0.1), both manuals and the guide say that José Ricci designed them, with the date and the city of Rotterdam, and that the code was written with Claude. The Apple II screen has no accents, so the name is written Jose there.
- Fixed in the manual and the guide: the free space on the 140K disks.
- Everything else is as in 2.5.

## Software v2.5 – 2026-12-24

- New: A2Convert 1.0, a separate program that comes with A2Works. It converts Word 97 (.doc) and Excel 97 (.xls) files and comma-separated text (.csv) to AppleWorks documents, and the other way round. It converts everything it can, and at the end a dialog lists the features that are not compatible with AppleWorks and were left out. It has its own manual, A2Convert-MANUAL.pdf.
- New: a 32 MB hard disk image, A2Works-DeskTop-32MB.hdv, with Apple II DeskTop and all its accessories, A2Works, A2Convert and the samples. It comes with every version from now on.
- New: a fourth 140K disk, with A2Convert. The two 800K disks have it too.
- Fixed: a document after the 15th entry of a folder could not be opened. The fault was in all the versions before.
- Known: the converted files have been read with LibreOffice and other programs, not with Word or Excel. The Apple II has no accented letters, so they lose their accents.
- Checked: 463 Word and Excel files converted in the IIe emulator, with the same result as the reference build on another computer, with 8 MB of extra memory; 461 of them also with 128K (the other two need more memory). 380 AppleWorks documents converted to Office. Disk changes with a single 140K drive. Start and mouse in the IIgs emulator. A2Works compared with 2.4 in 38 sets of scripts and 26 random sessions.

## Software v2.4 – 2026-12-24
- New: the size of a document depends on the memory that is free, not on a fixed limit of 60K. Open documents share all the memory, and at least 20K is kept for each one. A database holds up to 7,200 records with extra memory (1,500 before).
- New: up to 10 documents open at once with 256K or more of extra memory; 3 with 64K, 6 with 128K and 9 with 192K.
- New: with 128K, asking for a second document explains that it needs extra memory. As before, there one document can be open.
- New: the clipboard holds up to 31K, or what fits in the free memory.
- Changed: long texts keep the place of their lines, so after a change it is not necessary to count them all again. The first time you go to the end takes about 10 seconds for each 100K at 1 MHz.
- Changed: with 128K, a new document has about 20K (21K to 25K before), and Undo needs some free memory: in a document of more than about 10K some changes cannot be undone.
- Changed: some operations are slower than in 2.3 and most are about the same. Measured at 1 MHz: sorting 300 records takes 10.8 seconds instead of 9.9, opening a text file as a spreadsheet of 480 cells 62 instead of 52, a new entry in it 2.7 instead of 2.5.
- Fixed: in a text, the cursor could go inside a hidden format command.
- Fixed: with the formatting lines on the screen, pasting, deleting, or choosing a style at one of them could damage that line. Text put there now goes on a line of its own before it.
- Files are the same as before: AppleWorks 2.0 documents.
- Tested with a text of 500K, a spreadsheet of 999 rows and 30 columns (339K) and a database of 7,000 records (234K).

## Software v2.3 – 2026-12-24
- Faster, with the same functions and results. Measured in an emulator at 1 MHz: in a spreadsheet with 480 cells, 128 of them formulas, an entry takes 1.8 seconds instead of 11.7 and a full calculation 7.6 instead of 15.3; scrolling the sheet down one screen 0.7 instead of 4.3; each letter typed in the word processor about 40% less; opening a 16K text file 6.9 seconds instead of 16; sorting a database of 300 records 8.1 instead of 22.8.
- Changed: after an entry, the spreadsheet computes only the formulas that depend on it. Calculate Now still computes all of them.
- Changed: the 140K disks have 1.5K to 2K less free space (27K, 11K and 12K).

## Software v2.2 – 2026-12-24
- Changed: the scroll bars are thinner (13 dots wide instead of 20, 7 lines high instead of 10).
- Changed: the text area is one character wider, and a full-size spreadsheet shows eight columns of the standard width instead of seven.

## Software v2.1 – 2026-12-24
- Added: each document has a window that can be moved and made larger or smaller, with the mouse (title and bottom right corner) or the keyboard (Windows menu: Move, Size, Full Size).
- Added: with extra memory, the other open documents are visible behind the one in use. A click brings one to the front.
- Added: a bar at the bottom in the word processor and the database when the window is narrower than the screen.
- Changed: the Windows menu is always there while a document is open.
- Changed: the clipboard holds 26K with extra memory (it was 28K). The 140K disks have less free room: 28K on disk 1, 13K on disks 2 and 3.

## Software v2.0 – 2026-12-23
- Added, word processor: markers and page numbers in Find, finding formatting, sticky spaces, pauses while printing, text from the keyboard, page breaks on the screen, tab stops, proportional letters.
- Added, spreadsheet: two windows side by side or one above the other, calculation by rows or by columns, cells that allow only labels or only values, page setup saved with the sheet.
- Added, database: moving the entries of the form, twelve kinds of condition joined with And, Or and Through, conditions and options for each report, three calculated columns, numbers aligned right, totals only, copies of reports, more options for labels, inserting categories.
- Added, all programs: opening VisiCalc, DIF and text (ASCII) files as sheets or databases; printing to the screen, the clipboard and DIF files; up to three printers, also with your own codes; copies; pausing; Print Screen; a help window for the keys (Open Apple-?).
- Added, start screen: list of files, formatting disks, printers, document folder. The settings are kept on the disk.
- Changed: Print Merge and Document Size are in the Print menu. Open Apple-E is now typing over in all programs; Center has no key.
- Changed: the programs on the 140K disks are compressed. The disks have free room again and start a little slower.
- Fixed: quitting could crash on a machine with 128K. Subtotals of a grouped report could show the wrong group.
- Not possible: opening Quick File documents, because their format has not been published.

## Software v1.0.9 – 2026-12-23
- Changed: Show Formatting, Show Formulas and Table or Form are now Open Apple-Y. The zero they used in 1.0.8 looked the same as the letter O, which is Open.

## Software v1.0.8 – 2026-12-23
- New: Undo in the word processor, the spreadsheet and the database (Edit > Undo, Open Apple-Z). It takes back the last change; choose it again to bring the change back. It goes back one step. With less than 384K of extra memory, a change to more than about 10K of a document cannot be undone.
- Changed: Show Formatting, Show Formulas and Table or Form are now Open Apple-0, because Open Apple-Z is Undo.
- Changed: with a large memory card, up to 10 documents can be open instead of 11. One bank holds what Undo needs.
- Fixed: in the spreadsheet, typing in a cell while a block was selected could leave stray characters on the sheet.

## Software v1.0.7 – 2026-12-23
- New: in the spreadsheet, hold Shift and click a cell to select everything from the current cell to that one. Shift with the arrows selects too, and an arrow without Shift ends that selection.
- New: on computers where programs cannot read the Shift key (IIc, and IIe without numeric keypad or shift key modification), Open Apple-click does the same as Shift-click.
- Fixed: pasting before anything had been copied could erase the current cell. It now says that the clipboard is empty.

## Software v1.0.6 – 2026-12-23
- Changed: in the spreadsheet, pasting a copied formula always adjusts its cell references to the new place, without asking. Formulas that are cut and pasted still point at the same cells.

## Software v1.0.5 – 2026-12-23
- Fixed: in the spreadsheet, a block selected across several columns was not marked completely on the screen. The selection itself was right.

## Software v1.0.4 – 2026-12-23
- Changed: the volume of the disk with Apple II DeskTop is now called A2Desktop. It had the same name as the A2Works disk, so ProDOS and DeskTop could not use both at once. The programs are the same as in v1.0.3.

## Software v1.0.3 – 2026-12-23
- New: the Windows menu. When two or more documents are open, it lists Desktop (the start screen) and every open document, and goes to the one you choose. A check mark shows the current one.
- New: documents without a name are called Untitled, Untitled 2 and so on, so they can be told apart.
- Fixed: an entry still being typed in the spreadsheet or the database was lost when you chose New, Open, Close or Desktop. It is now accepted first.
- Fixed: check marks in the menus did not always match the document after changing to another one.

## Software v1.0.2 – 2026-12-23
- Fixed: a formula can be edited. Click it in the line above the sheet to put the cursor there; the arrows move the cursor inside it instead of changing cells.
- New: while editing a formula, click a cell after an operator to insert its name at the cursor.
- New: in the database, click inside an entry you are typing to move the cursor.
- Fixed: the cell name and the free memory disappeared from the top line when the sheet was scrolled during an entry.

## Software v1.0.1 – 2026-12-23
- Fixed: with a RamWorks card, the start screen could list documents that did not exist.
- Fixed: the scroll bars now show which part of the document is on the screen, and move the text without moving the cursor.
- New: hold the mouse button on a scroll bar arrow or track to keep moving.
- New: the spreadsheet has a horizontal scroll bar. It shows 14 rows instead of 15 to make room for it.
- Changed: File > New asks which kind of document to create.
- Fixed: double-clicking a file in the Open window; the time allowed between clicks was too short.
- Fixed: the last cell of a selection was drawn one line shorter than the others.
- The start screen no longer has a scroll bar, which had no use there.

## Software v1.0 – 2026-12-23
- First release: word processor, spreadsheet and database on the Apple II DeskTop toolkit.
- Uses AE RamWorks-compatible memory (IIe, IIc) and extra IIgs memory to keep several documents open.
- Five disk images: 800K with DeskTop, 800K without DeskTop, and a set of three 140K disks.
- Installation and user manual (`MANUAL.pdf`).
- Tested in IIe and IIgs emulators; not yet run on real hardware or on a IIc.
- Not implemented: split windows and recalculation order (spreadsheet), custom form layout (database).
