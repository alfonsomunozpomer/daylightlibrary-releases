---
layout: default
title: Daylight Library manual
---

# Daylight Library manual

Daylight Library keeps your PDFs, EPUBs, Markdown and HTML files in one folder on a [Daylight DC-1](https://daylightcomputer.com/)
tablet, and lets you read them, mark them, write on the PDFs, keep [notebooks](#notebooks) and find everything again.

The documents in the pictures are made up.

Words in **bold** are the names of buttons and sections as you see them on screen. In portrait,
some buttons show only their icon.

A button's shape says what it does:

- A **pill**, with round ends, acts as soon as you tap it. If what it does can't be undone or costs money, it asks first.
- A **rectangle** with rounded corners opens a window or another screen. Nothing changes until you choose something there.
- An **underlined link** with an arrow out of a square opens a page outside the app.

A button that would change nothing right now is grey. A window that only tells you something closes with its cross. In one
that asks something, a tap outside it or Android's Back is the same as **Cancel**, or **Not now**.

* Contents
{:toc}

## Getting started

### Install the app

The app is made for one device, the DC-1, and needs Android 13 or later. It is not in an app store.

1. On the DC-1, open the [Releases page](https://github.com/alfonsomunozpomer/daylightlibrary-releases/releases)
   and download the `.apk` file of the newest release.
2. Open the file. If Android asks, allow your browser to install unknown apps.

To get updates without repeating this, use [Obtainium](https://github.com/ImranR98/Obtainium), an
app that installs updates straight from GitHub. The
[README](https://github.com/alfonsomunozpomer/daylightlibrary-releases#install-and-update)
has the steps. An update installs over the old version and keeps your library.

### Choose the library folder

The library is one ordinary folder on the tablet. Every document you add is copied into it. The app asks
for the folder the first time it opens.

1. Tap **Choose a folder**.
2. Pick an empty folder, or one that already holds documents. You can make a new one in the picker.
3. The app looks through the folder and its subfolders and says what it found, such as "42 documents, and
   3 other files (notes.txt, cover.jpg, data.csv) that the Library won't show."
4. Tap **Use this folder**, or **Choose another folder**. If the folder is empty, you can also tap
   **Restore from a backup**.

The Library shows PDF and EPUB files, and [Markdown and HTML files](#add-markdown-and-html-files-that-are-in-the-library-folder)
if you want them. Other files can stay in the folder: the app leaves them as they
are, and hidden files are not counted. Choosing a folder does not move or change anything in it.

If you have a backup, pick an empty folder for it, and see
[Restore a backup](#restore-a-backup).

Android does not let apps use the top of the storage or the whole Download folder
([Android documentation](https://developer.android.com/training/data-storage/shared/documents-files)).
Pick or make a folder inside, such as `Documents/Library`.

### Add your first documents

1. Tap **Add files**, the black button with a sheet and a plus at the right under the tabs. When the tablet lies on its side, the
   button has its name on it.
2. Pick one or more PDF, EPUB, Markdown (`.md`) or HTML files.

The files are copied into the library's **Inbox** and marked **Unread**. The app then asks
whether to [delete the originals](#delete-the-originals).

## Adding documents

While files are being copied, a strip along the bottom of the screen shows how far it is. Tap **Stop**
there to end it. Files copied so far are kept.

### Where added files go

| How you add them | Where the copies go |
| --- | --- |
| **Add files** while a folder is open in **Library** | That folder |
| **Add files** anywhere else | The Inbox |
| Sharing from another app | The Inbox |
| A watch folder | The Inbox |

The **Inbox** is the first row in the **Library** view. It shows only while something is in it,
unless you turn on **Always show the Inbox** in **Settings**, below the library folder.
While the app reads the titles, authors and tags of new files, the right of this row shows how far it is.

### Delete the originals

Adding a file copies it, so you end up with two: the original and the copy in the library. After
**Add files**, the app asks once whether to delete the originals:

- **Keep** leaves them where they are.
- **Delete** removes them. You can't get them back, but the copies in the library stay.

The app reads each original and its copy again first, and deletes the original only if the two are the
same. It never offers to delete a file it skipped, a file from an app or storage that doesn't let other apps
delete files, or a file that is in the library folder. Files shared from another app always stay.

For [watch folders](#watch-folders) there is a setting instead of a question.

### File a document from the Inbox

Tap **⋮** beside a document in the Inbox. Its [actions](#the-actions-of-a-document-or-folder) slide in:

- **Move to library**, the arrow into three books, puts it at the top of the library.
- **Move to folder**, the arrow into a folder, lets you pick a folder.
- **Remove**, the bin, moves it to the Trash.

To deal with the whole Inbox at once, tap the ticked box beside **Library** and **Browse**, then **Select all**, and
an icon at the bottom: the arrow into a folder moves everything to a folder you pick, and the bin moves it to the Trash. See
[Work on many documents at once](#work-on-many-documents-at-once). **Restore** in the Trash brings a document back to the Inbox.

### Add Markdown and HTML files that are in the library folder

Other apps may have put Markdown and HTML files in your library folder that you don't want in the library, such as
notes or parts of a program. So the app asks about them for each library folder, until you choose one of the first two:

- **Add them** puts them all in the library, and those that appear in the folder later too.
- **Leave them out** changes nothing. They count as other files. To add them later, open **Settings** and tap
  **Add Markdown and HTML files** under **Library folder**. It is greyed out when there are none left to add.
- **Not now** closes the question, and the app asks again the next time it starts.

Files that you add yourself, with **Add files** or by sharing them, are always in the library.

When a browser saves a web page, it can put the page's parts in a folder beside it, whose name ends in `_files`. HTML
files in such a folder are never added.

### Share from another app

In the other app, share a PDF, EPUB, Markdown or HTML file and choose **Add to Daylight Library**. Check the list of files,
then tap **Add**.

### Watch folders

A watch folder is a folder outside the library, such as one your browser saves to. New documents that
appear in it are copied into the Inbox without asking.

To set one up, open **Settings**, find **Watch folders** and tap **Add watch folder**.

- Documents already in the folder when you add it are left alone.
- Files already in the library are skipped.
- While the app is open, new files arrive within seconds. While it is closed, the folders are checked
  every 15 minutes, 30 minutes, 1 hour or 3 hours, as you choose. Android may wait longer while the
  tablet sleeps, and checks pause while the battery is low.
- **Check now** looks straight away.
- **Remove** stops watching a folder. Its files are not touched.
- If you rename, move or delete a watch folder, Settings says that it is gone. Remove it, and add it again
  under its new name.
- **Delete originals**, a switch below each folder, deletes each file from that folder once it is safely in the Inbox, with the
  same check as [above](#delete-the-originals). It is off until you turn it on, and you can't get deleted
  files back. Files that were skipped, or copied while it was off, stay in the watch folder.

### When a file is already in the library

The app compares each file you add with the documents you have. It recognises an exact copy, a copy
that differs only in its details (such as title or tags), and a file with the same text. You can then:

- **Skip** the file.
- **Save another copy**, which gets a numbered name such as `smith (2).pdf`.

When you add several files, you can give the same answer for the rest of the batch.

## Finding documents

<figure>
<img src="assets/images/library.png" width="1184" height="1584" loading="lazy" alt="The Library view: the Inbox, the Notebooks, the Trash, two folders, the first with a star in its icon, a document with a star, a notebook, and another document, with their pictures and titles.">
<figcaption>The <strong>Library</strong> view. Papers is a favourite folder, so it comes before Books. Under the folders is a favourite that is being read and has a notebook, and then a notebook of its own</figcaption>
</figure>

The tabs at the top switch between two views. **Library** shows your folders. **Browse** shows every
document in one list.

The picture beside a PDF is its first page, or the page you left it on, in the shape of that page. Marking a
document as finished takes it back to its first page, with a check mark on its corner. If you read it again, the
picture follows the page you leave it on, and the check mark stays. A document you are reading has a black ribbon
hanging from the top of its picture, and an unread one has no mark. A [favourite](#favourites) has a black
star in the top left corner.

An EPUB shows its cover until you read past its first page: the picture that the book says is its cover, or else one that fills most of
its first page. An EPUB without either, a Markdown file or an HTML file shows its title instead. After that they all show the page you left them on, as it
looked in the reader, or what was last on the screen if you read it as one long text (**Continuous**). Marking one as finished takes it back to its cover or title until you read it again.

Beside the date, a document you have opened says which page you left it on and how many it has, such as **42/100
pages**, whether or not you marked it as started. Nothing shows for a document still on its first page or already
marked **Read**. An EPUB has
other page numbers with another text size, or with the tablet on its side, and the list shows those from when you
last read it. An EPUB, Markdown or HTML file shows a percentage instead, such as **42%**, if you left it in
[Continuous](#scroll-or-turn-pages), and its pages if you left it in **Pages**.

Each document has three dots, **⋮**. Tap them for its [actions](#the-actions-of-a-document-or-folder), such as its
[reading status](#reading-status) and **Details**, which slide in over the row. Tap anywhere else on the row to open it. Its picture grows into the page, and when you go back to the library the page shrinks into the
picture again. In the compact view, documents open and close without this. A document you have read before shows the page you left it on
right away, even if a long book takes a moment more to open. Until then you cannot turn or write on the page, but a tap shows the
way back to the library.

### Sort

The **Library** view is always in alphabetical order. The Inbox, the Notebooks and the Trash come first, then your [favourite folders](#favourite-folders), the
other folders, your [favourite documents](#favourites) and the other documents, each by name or title. It is the same inside every folder.

For another order, tap **Browse** and then **Sort**, the second button under the tabs. A panel slides in at the left with the ways to order the
documents, and moves the list to the right. The one with a dot is the order in use. Choosing another closes the panel, and so does its cross or
another tap on **Sort**. You can use the list beside the panel while it is open.

- **Alphabetically** goes by title, ignoring capitals, accents and punctuation: *“…and then”* goes under A.
- **By date, newest first** and **By date, oldest first** go by publication date.
- **By author** goes by the first author's surname.
- **By last opened** puts the document you opened last at the top, even if you didn't turn a page, so you see everything you read lately in one list.

Documents with no date or no author, and those you never opened, come last.

The app remembers your choice.

### Compact view

<figure>
<img src="assets/images/compact.png" width="1184" height="1425" loading="lazy" alt="A list with one line for each document: its title, a star for favourites, a notepad for a notebook, its authors, and a check mark or the pages read.">
<figcaption><strong>Browse</strong> in the compact view</figcaption>
</figure>

To see more documents at once, open **Sort** in **Browse** and turn on **Compact view**. Each document then takes one line,
with its title, its authors and how far along you are, such as **42/100** for pages or **42%**. A document marked
**Read** has a check mark there instead. Folders get lower rows too. The pictures, the dates and the folder of each
document are left out, and a [favourite](#favourites) has its star after the title. The notepad of a document with
a [notebook](#notebooks) is after the title too, and opens the notebook. A [notebook without a document](#notebooks-without-a-document)
has a notepad and its number of pages at the right. The actions
behind **⋮** are all on one line.

It applies to **Library**, **Browse** and search results, and the app remembers it. With the tablet upright, the authors are left out while a panel
is open beside the list.

### Search the library

<figure>
<img src="assets/images/search.png" width="1184" height="1584" loading="lazy" alt="The search panel open beside the list, with the word lindqvist typed and three documents found.">
<figcaption>Searching for an author. The list narrows as you type</figcaption>
</figure>

1. Tap **Browse** and then **Search**, the magnifying glass under the tabs. A panel slides in at the left, ready to type.
2. Type part of a title, an author's name or a keyword. The list beside the panel narrows as you type.
3. Tap a result to open it. To give the list the whole width, close the panel or tap the search key on the keyboard. The results stay.

The search covers the whole library, whichever filter is in use, except the Trash. Each result
shows its folder, and the results follow the order chosen in **Sort**.

- Below the search box, turn off **Title**, **Author** or **Keywords** to leave it out of the search. The
  app remembers this until you close it.
- Every word has to be found, in any order. *munoz genomics* finds a genomics paper by Muñoz.
- Capitals and accents do not matter.
- Tags count as keywords. Type *politics*, or the whole tag, *area/politics*.
- A document without a title is found by the name the library shows for it.
- The text inside documents is not searched. For that, open one and
  [search in it](#search-in-a-document).

The results stay while you open documents and come back. The line above them shows what you searched for.
Tap **Clear** there, or use Android's Back, to return to the documents you saw before. Tapping
**Library** or **Browse** also ends the search.

### Browse by favourites, status, tag or author

<figure class="wide">
<img src="assets/images/browse.png" width="1584" height="1184" loading="lazy" alt="The Browse view with the tablet on its side: reading statuses and areas in the sidebar, each with a number, and the documents beside it.">
<figcaption><strong>Browse</strong> with the tablet on its side, where the sidebar is open from the start</figcaption>
</figure>

- The format tabs above the list show **All** documents or only **PDF**, **EPUB**, **MD** (Markdown) or **HTML**.
- The sidebar starts with your [To Read](#to-read) list and your [Favourites](#favourites). Then come
  reading statuses, areas, topics, forms, versions and authors, with the number of documents in each. The first button under the
  tabs opens and closes it. With the tablet on its side it is open from the start.
- The sidebar shares its place with **Sort** and **Search**, whose buttons are beside its own, so only one of them is open at a time. It comes back when you close the other one, or tap its
  button. What you picked in it stays in use meanwhile, and is named above the list.

Tap a value in the sidebar to show only its documents. One value applies at a time, so tapping another
replaces it. To see everything again, tap the same value or tap **Clear**.

If areas, topics, forms, versions or authors have more than 10 values, the section shows the 10 with the most
documents, most first. Tap **All** beside the section's name for the whole list in alphabetical order, and **Top 10** to
go back. A value you picked stays in the short list even if it isn't one of the 10. Each section stays as you left it
until the app closes.

*No area*, *No topic* and *No author* find documents that still need details. Tap a section's heading
to hide or show it.

### Reading status

A document is **Unread**, **Reading** or **Read**, and every document you add starts as **Unread**. Tap **⋮**
beside it and then **Status**, or **Status** at the top right of the bars while reading, to see which it is. Then tap **Start** when
you begin reading it and **Finish** when you are done. Opening a document does not change its status, but the
app offers to mark it as read when you tap to go on from its last page, or from the end of its text in **Continuous**.
**Mark as read** there also closes the document, and you are back where you opened it.

The same window names the document and shows when it was added to the library, started and finished. It stays
open until you tap the cross or outside it, or go back. *Not yet* means that the document hasn't got that far, and *Not
recorded* that the app doesn't know.

To change a date, or fill in one that wasn't recorded, tap it or the calendar beside it. Pick a day up to today,
then tap **Use**. The arrows at the top step through months and years.

- **Start** makes the document **Reading** and sets the date started. **Finish** makes it **Read** and sets the
  date finished. You can finish one you never started here, such as a book you read before adding it.
- **Unread** takes it back to the start. After finishing one by mistake, or to read it a second time, tap **Start**.
- The button for the current status is grey and does nothing.
- Only one of each date is kept, so starting or finishing a document again replaces the earlier one with today's.
  To keep the earlier one, change the date back or undo the change.
- **Unread** hides the dates started and finished, but the app keeps them until you start or finish again.

<figure class="small">
<img src="assets/images/status.png" width="574" height="936" loading="lazy" alt="The Reading status window: the title and authors, the status and dates, the buttons Unread, Start and Finish, and the To Read switch.">
<figcaption>The window behind <strong>Status</strong></figcaption>
</figure>

Nothing is saved until you close the window. Once you change something, a curved arrow shows up beside the status.
Tap it to put everything in the window back to how it was when you opened it. If you close the app itself while the window is open, the changes are lost.

When the app offers to mark a document as read on its last page and you had finished it before, it shows both
dates and asks which one to keep.

The status and the dates are kept in the app, not in the file.

### To Read

**To Read** is your list of what to read next. To put a document on it, tap **⋮** beside it, then **Status**, and turn on
**To Read**. To see the list, open the **Browse** sidebar and tap **To Read** at the top.

A document leaves the list when you start or finish it, or when you turn **To Read**
off. The switch is greyed out while you are reading the document. You can put one you have already read on the list, to
read it again.

### Favourites

Add a document to your favourites to find it again quickly:

- In the **Library** or **Browse**, tap **⋮** beside it and then the star.
- While reading, show the bars and tap the star at the top right, beside **Status**.

The star turns solid black. A bar at the bottom of the list has **Undo**.

A favourite has a black star in the top left corner of its picture. In the **Library** it comes before the other documents in the
same folder. To see all your favourites, open the **Browse**
sidebar and tap **Favourites**, below **To Read**.

To take a document off the list, tap the star again.

Favourites are kept in the app, not in the files. They stay with a document when you move or rename it, and backups
include them. Documents in the Trash have no star to tap, but one that was a favourite still is when you restore it.

A notebook [without a document](#notebooks-without-a-document) has a star behind **⋮** like any other document. A document and its own notebook share one star: add either
and both are favourites. In **Notebooks**, the star of a document's notebook is beside its bin, and the favourites come first.

#### Favourite folders

To keep a folder at hand, tap **⋮** beside it in the **Library** and then the star. The folder gets a black star in the middle of its
icon and moves up, before the other folders in the same place. Several favourites are in alphabetical order. They also come first when you
pick a folder to move something to. For several folders at once, [select them](#work-on-many-documents-at-once) and tap the star at the bottom.

To make it an ordinary folder again, tap **⋮** and the star, which is now filled. Either way, a bar at the bottom has **Undo**.

A folder stays a favourite when you rename or move it in the app, and when you restore it from the Trash. If you rename or move it in
another app, add it again. Favourite folders are not under **Favourites** in **Browse**, which lists documents only, and what is in a
favourite folder doesn't become a favourite. Backups include them.

## Organising the library

### Folders

Folders in the **Library** view are real folders inside your library folder.

- **Open a folder** by tapping it. The books beside the library's name become a
  caret, which goes back up.
- **Make a folder** with **New folder**, the folder with a plus. It goes inside the folder that is
  open, or from **Browse** in the folder that you last had open in **Library**. The window's title says that folder's whole path, or as much of it as fits. The name
  **New folder** is in the box and selected, with a number if there is one already: type another, or leave it. Then press Enter on the keyboard to make the folder, or tap **Cancel**. The Inbox, the Notebooks and the Trash cannot hold new folders: if you last had one of them open, **Browse** makes the folder at the top of the library.
- **Make a notebook** with **New notebook**, the black button with a notepad beside it, in the folder that is open, and type its title. See [Notebooks without a document](#notebooks-without-a-document).

Each folder's row says what is in it and in the folders inside it, for example *12 documents, 3 other
files*. Other files are those the library does not show, such as pictures or notes. *Empty* means that
there are no files at all, apart from hidden ones, which are not counted.

### The actions of a document or folder

Tap **⋮** beside a document or folder. Its actions slide in from the right over the row, and a cross takes the place of the
three dots. A document has **Status** and **Details** above, and four icons below them. A notebook has the same without **Status**, and a folder has only the icons:

<figure class="wide">
<img src="assets/images/actions.png" width="1184" height="269" loading="lazy" alt="One row of the list with its actions open: Status and Details above four icons, the first a black star, and a cross.">
<figcaption>The actions of a document</figcaption>
</figure>

| Icon | What it does |
| --- | --- |
| A star | **Add to favourites**, or **Remove from favourites** if it is filled. See [Favourites](#favourites) |
| A text box with a cursor | **Rename** |
| An arrow into a folder | **Move to folder** |
| A bin | **Remove**, which moves it to the Trash |

In the Inbox, a document has an arrow into three books instead of the text box, for **Move to library**. In the
[compact view](#compact-view), everything is on one line. [The Trash](#the-trash) has two icons of its own.

Tap the cross to close them without doing anything. Going back, scrolling the list, and tapping **⋮** beside another
document or folder close them too.

### Move a document

Tap **⋮**, then the arrow into a folder. Open the folder you want and tap **Move**.

Its status, page and details go with it, and it stays a favourite.

To move many at once, see [Work on many documents at once](#work-on-many-documents-at-once).

### Rename or remove

Tap **⋮** beside a document or folder:

- The text box with a cursor, **Rename**, changes its name in the library folder. To change a document's title, use
  [Details](#titles-authors-and-tags). The name is in the box and selected, for a file without its extension, such as *.pdf*, which has to stay. Type another, and press Enter on the keyboard to rename it, or tap **Cancel**.
- The bin, **Remove**, moves it to the Trash. A folder keeps everything inside it.

To rename many files in one go, see [Rename many files](#rename-many-files).

### Undo

When you move, rename or remove something, a black bar at the bottom says what was done. Tap **Undo** on it within 5 seconds to take it
back, also for many documents at once.

It does the same when you add a document or folder to your favourites in the **Library**, or take it off them, as it then changes places. It also does when you
[select documents and folders](#work-on-many-documents-at-once) and tap the star. **Undo** changes only what the
star changed, so a document that was a favourite before stays one.

The bar also shows, with **Undo**, when a document leaves the list you are looking at because you removed it from your favourites or changed
its status in **Browse**. If something can't be undone, for example because another file has taken its old name, the app says why.

What you removed can still be restored from [the Trash](#the-trash) later. **Delete** can't be undone.

### Work on many documents at once

1. Tap the ticked box at the top, to the right of **Library** and **Browse**. It turns black, the rows slide right, and every
   document and folder gets a box. The Inbox, the Notebooks and the Trash can't be selected, but the documents in the Inbox and
   the Trash can: open them first. The ticked box is grey where there is nothing to select.
2. Tap the ones you want. **Select all** selects everything in the list, or nothing when everything is
   selected already. At its right is how many are selected.
3. Tap an icon at the bottom:
   - The star adds the selected documents and folders to your favourites. It is filled when all of them are favourites already, and
     then removes them from your favourites. It leaves what is in the folders as it is.
   - The arrow into a folder lets you pick a folder to move them to, as for one document.
   - The bin moves them to the Trash.
   - In the Trash, there are two icons instead: the arrow that curves back, **Restore**, and the bin with a cross, **Delete**, which asks
     first.
4. To stop selecting, tap the black ticked box again, or use Android's Back. Selecting also stops by itself once the documents are
   moved, removed, restored or deleted.

<figure>
<img src="assets/images/select.png" width="1184" height="1584" loading="lazy" alt="Three documents with boxes, two of them ticked, and a star, an arrow into a folder and a bin at the bottom.">
<figcaption>Two documents selected</figcaption>
</figure>

This works in **Library**, in **Browse** and on the results of a search.

- A selected folder is moved or removed whole.
- Only what is in the list is changed. If you select documents and then search, those that leave the list are
  left alone.
- While files are being moved, restored or deleted, a strip at the bottom shows how far it is. **Stop** ends it
  after the file it is working on. Files already dealt with stay as they are now.
- If something can't be done, for example because the folder has a file with that name, the app carries on
  with the rest and lists what was left at the end.

To rename many files, or to fill in the details of many documents, open **Settings**: see
[Rename many files](#rename-many-files) and [Fill in many documents](#fill-in-many-documents).

### Rename many files

The app can name files after their details, for example
`2024-05-17 — Notes on Paper Bridges (Fenwick, Ada).pdf`. You see every new name before
anything changes.

1. In **Settings**, under **Library maintenance**, tap **Rename files**.
2. **Name files as** holds the pattern for the names. Type in it, and tap **Date**, **Year**, **Title**,
   **Author** or **Surname** to add that detail. A made-up example shows the result. **Reset** goes back to
   the first pattern. The app remembers yours.
3. To work on one folder, tap **Choose folder**. The folders and documents are listed as in the **Library**
   view. Tap a folder to open it, and **Choose** to pick the one that is open. Turn off **Include subfolders**
   to leave out the folders inside it. At the top of the library, that leaves out the Inbox too.
4. Go through **Files to rename**. Each row has the document's title, authors and date, and below them its
   present and new file name. Tap a row to leave the file out, or tap the box above the list to select or
   deselect all. If something is wrong, tap **Details** to correct it. The new name follows.
5. Tap **Rename**. The files are renamed at once.

<figure>
<img src="assets/images/rename.png" width="1184" height="1584" loading="lazy" alt="The Rename files screen: the pattern, a made-up example, the folder, and a list of files with their old and new names.">
<figcaption>Every new name shows before anything changes</figcaption>
</figure>

The app lists each file's old and new name as it renames it. **Stop** ends it after the file it is working on.
A file that can't be renamed is in the list too, with the reason. When it is done, **Undo** gives the files their old names back, and then
becomes **Redo**. Both work until you close the screen. They keep their status, page and details either way, and
favourites stay favourites.

- A document that is missing any detail in the pattern is not renamed. These are listed below the others, under
  **Files that cannot be renamed**, with what each one is missing. Tap **Details** to fill it in, and the
  file moves to **Files to rename**. [Claude can fill in what is missing](#fill-in-many-documents).
- Files that already have the name the pattern gives are not listed.
- With two or more authors, the name has the first one and *et al.*
- When two files would get the same name, the second becomes `… (2)`.
- Characters that a file name can't have are replaced, such as a colon with a dash. Very long titles are
  cut at a word.
- Files in the Inbox are included. Those in the Trash are not.

### The Trash

The **Trash** is near the top of the **Library** view while it holds documents or folders,
or always if you turn on **Always show the Trash** in **Settings**, below the library folder. Its row says
what is in it, for example *2 documents and 3 other files in 4 folders*, or *3 empty folders*. Documents in it do not
appear in **Browse**. Open it and tap **⋮** beside an item. A document has **Status** and **Details** there too. The two icons are:

- The arrow that curves back, **Restore**, puts it back where it was, under the name it had. If something else there has that name by now, the
  app says so and the item stays in the Trash. Rename or move the other one first.
- The bin with a cross, **Delete**, removes the file or folder from the tablet for good, after asking you to confirm. This
  cannot be undone. The marks in an EPUB, Markdown or HTML file are deleted too. A folder goes with everything in it, and the question counts the files in it that the
  library does not show, such as pictures or notes, as *other files*. A document's [notebook](#notebooks) goes with it, and the question says how many pages it has. One that is [a PDF kept in its
  folder](#import-a-pdf-as-a-notebook) stays, unless you tick the box in the question.

The Trash can hold several documents or folders with the same name. The later ones get a number there, such as *Report (2).pdf*, and lose it
when you restore them.

To empty the Trash, tap the ticked box beside **Library** and **Browse**, then **Select all**, and the bin with a cross, **Delete**, in the bar below. That deletes its folders and everything else in it,
also files that the library does not show. The app asks once, and says how many documents, folders and other files go. The marks and comments in EPUBs, Markdown and HTML files in it
go too. To restore or delete only some, [tick only those](#work-on-many-documents-at-once).

### Changes made in other apps

You can also work on the library folder with a file manager or a sync app. The library follows: files
added there appear, files deleted there leave, and files moved or renamed there keep their status and
page. To catch up at once, tap **Rescan** in **Settings**.

If a file goes missing, the app keeps its status, page, dates and marks, and whether it was a favourite, for 30 days. Put it back in the same
place, with the same name, within that time and it carries on where you left it. After that they are removed. To remove them at once,
see [Clean up old records](#clean-up-old-records).

## Reading

Documents open full screen, on the page where you left them. One that was zoomed in opens at the same zoom and the same part of the
page, and the [locks of the zoom](#lock-the-zoom) and of the [direction](#move-in-one-direction-only) are as you left them. Each document keeps its own, and so does its
[notebook](#notebooks).

A very long EPUB can take many seconds to open the first time, because the app has to lay out the whole book to number its
pages. A bar shows how far it is. A book with thousands of formulas takes longer still that first time, before the bar comes,
to draw them. The app remembers the page numbers, so the same book opens much faster after that. It has to lay out the book
again when you change its text size, fonts or layout, turn the tablet the other way for the first time, or change the file.

<figure>
<svg viewBox="0 0 300 400" role="img" aria-labelledby="zones-title">
  <title id="zones-title">A page with a left side that goes back, a middle that shows the bars and a right side that goes forward</title>
  <rect x="2" y="2" width="296" height="396" rx="14" fill="#fff" stroke="#000" stroke-width="3"/>
  <g stroke="#000" stroke-width="2" stroke-dasharray="6 6"><path d="M85 4V396M215 4V396"/></g>
  <g fill="none" stroke="#000" stroke-width="4" stroke-linecap="round" stroke-linejoin="round">
    <path d="M52 160L34 178L52 196"/><path d="M248 160L266 178L248 196"/>
    <path d="M130 166H170M130 178H170M130 190H170"/>
  </g>
  <g font-size="15.5" text-anchor="middle">
    <text x="44" y="230">Previous</text><text x="44" y="251">page</text>
    <text x="150" y="230">Show or hide</text><text x="150" y="251">the bars</text>
    <text x="256" y="230">Next</text><text x="256" y="251">page</text>
  </g>
</svg>
<figcaption>What a tap does, depending on where you tap</figcaption>
</figure>

### Move around

| To do this | Do this |
| --- | --- |
| Turn the page | Tap near the left or right side with a finger, or swipe. With the bars shown, you can also tap **<** or **>** beside the page number, with a finger or the pen |
| Show or hide the bars | Tap the middle. A page too tall to fit between the bars shrinks, and grows back when they go. One that is less tall keeps its size, and only moves as far as the bars would cover it. A page that is zoomed in, or whose zoom is [locked](#lock-the-zoom), keeps its size and goes under them |
| Zoom in or out | Spread or pinch two fingers. Drag to move around a zoomed page |
| Show the whole page again | While zoomed in, tap twice quickly in the middle with a finger |
| See all pages as thumbnails | Show the bars and tap the four squares to the right of the padlocks. Or, with the whole page showing, pinch your fingers together until it is half its size or smaller, and let go. Everything over the page but the title fades out as you pinch. If you let go sooner, the page grows back and the rest returns with it. A small notepad under a page means that it has notes, and a speech bubble that it has comments, unless you hide them. Tap a page to open it, or go back to the one you were on, at the zoom you left it, with the caret at the top left or the back gesture. If the [drawer of tools](#open-the-drawer-of-tools) was open, it closes |
| Jump to a chapter | Show the bars and tap the **Contents** icon at the top right |
| Find what you marked or wrote | Tap **Marked passages** at the top of [the same panel](#the-passages-you-marked) |
| Go back to the library | Show the bars and tap the cross at the top left, or use Android's Back |

<figure class="wide">
<img src="assets/images/bars.png" width="1184" height="249" loading="lazy" alt="The two bars at the top of the reader, for an EPUB.">
<figcaption>The bars at the top for an EPUB. Second row, from the left: tools, text size and fonts, layout, lock the zoom, move only up and down, move only sideways, all pages, search, contents, the document or its <a href="#notebooks">notebook</a>, and notes and comments. A PDF has no text size and layout</figcaption>
</figure>

Taps near the sides, and **<** and **>**, turn the page while you are zoomed in too. The zoom stays. The next page shows its top and the previous one its
bottom, as far to the side as you were, so that you can read down a column from page to page.

A soft shadow shows where the page ends when it is narrower or shorter than the screen. It is only on
the screen, never in the file.

The section you are reading is shown white on black. The same panel has [the passages you marked](#the-passages-you-marked), and opens at them
in a document without a table of contents.

### Lock the zoom

Turning the page keeps the zoom. Lock it as well so that a pinch by accident doesn't change it.

1. Zoom in and drag the page to where you want it.
2. Show the bars and tap the magnifying glass with a padlock in it, at the top. The padlock closes, and the icon turns
   white on black.

While the zoom is locked:

- Dragging still moves the page.
- Pinching does nothing, so it does not open the page thumbnails either. The four squares at the top do.
- A page opened from **Contents** or the thumbnails shows at the same zoom.
- A search still moves the page to show its match.
- A page of another size keeps the zoom, and moves only as much as it takes to stay on the page.

Tap the icon again to unlock. Tapping twice in the middle shows the whole page and unlocks it too.

The lock stays when you close the document, open **Details** or turn the tablet, and only holds for that document. An EPUB whose pages have changed since, for example
because the tablet lies on its side now, opens at the top of its page at the same zoom.

### Move in one direction only

When you are zoomed in to the width of the text, a finger that drags the page up also moves it a little to the side.
Two arrows with a padlock, beside the magnifying glass with a padlock, stop that:

- **The arrow up and down** keeps the page from moving sideways, to read down a column of text.
- **The arrow from side to side** keeps the page from moving up or down, to go along a wide slide or table.

The one that is on shows white on black, with its padlock closed. Turning one on turns the other off. Tap it again to
unlock. Each document keeps this lock too when you close it.

The arrows only limit dragging. You can still pinch to zoom, unless you [lock the zoom](#lock-the-zoom) too, and a search still moves the page to show its match.

In a [text that scrolls](#scroll-or-turn-pages), the arrow from side to side is greyed out.

### Search in a document

1. Show the bars and tap the magnifying glass at the top right, the one without a padlock.
2. Type what you are looking for and tap **Find**, or the search key on the keyboard.
3. Step through the matches with the carets: left for the one before, right for the next one.

The search goes to the first match on the page you are reading, or to the nearest one after it. The count
beside the box says which match you are on and how many there are, such as *3 of 17*, or *3 of 17 so far* while the app still looks through a long document. If the bars would
cover the match, the page moves to show it, and moves back when you hide them.

To see all the matches, tap the list icon beside the carets. Each one shows with its page and the words
around it, and the current one is white on black. Tap one to go to it.

<figure>
<img src="assets/images/matches.png" width="1184" height="1584" loading="lazy" alt="The list of matches for the word coins, each with the words around it and its page number. The current one is white on black.">
<figcaption>The list of matches</figcaption>
</figure>

In a [notebook](#notebooks), the search finds what is printed on its pages: those of an imported PDF and the headings of notes. Handwriting
isn't searched. A document and its notebook each have their own search. The words you typed are still there when you come back.

Capitals and accents don't matter: *munoz* also finds *Muñoz*. A match can run over the end of a line,
also where a hyphen splits a word.

Matches are outlined in black, the current one with a thicker line. The cross in the box removes them, and
tapping the magnifying glass again closes the search. A scanned PDF that holds only images has no text to
find.

### Select and copy text

1. Tap and hold a word with a finger until it turns white on black. To select more, keep the finger down and drag it over the text.
2. To change where the selection starts or ends, drag the round handle above its start or the one below
   its end, with a finger or the pen. They move letter by letter.
3. In the bar that points at the words, tap the two sheets to copy them, or the A to [mark](#mark-text) them in the style it shows: highlight, underline,
   strike out or squiggly. It is the style of **Text marking** in the [drawer](#the-tools), where you can change it. The page with a plus adds [a note about them](#add-a-note-about-certain-words) to the notebook, and the
   speech bubble adds [a comment](#comments). A page with a chain is there too once the notebook has pages, to
   [link them to the words](#link-a-page-of-the-notebook-to-other-pages). The W [looks them up in Wikipedia](#look-up-words-in-wikipedia),
   and the Chinese character with an A [translates them](#translate-text).

This works whatever [tool](#the-tools) the pen has. While the pen is near the screen, a finger does not select, so that your hand can rest on the page as you write.

To drop the selection, tap the middle of the page. Writing beside it drops it too.

Copied text pastes as running paragraphs: line breaks inside a paragraph are left out, and so are the
hyphens that split a word between two lines. A word that always has a hyphen loses it when the line
happens to break there. A selection stays on one page. A page that is only a scanned image has no text to
select.

A formula in an EPUB is selected as a whole. One in an HTML file is selected only with the words around it, as it has no text of its own.

<figure>
<img src="assets/images/words.png" width="1184" height="1584" loading="lazy" alt="A page with selected words in white on black, a round handle at each end, and a bar above them with icons to copy the text, highlight it, add a note, add a comment, look it up in Wikipedia and translate it.">
<figcaption>Selected words, with the bar to copy them, mark them, write about them, look them up or translate them</figcaption>
</figure>

### Look up words in Wikipedia

[Select a word or a phrase](#select-and-copy-text) and tap the W in the bar.

- With the [Wikipedia app](https://play.google.com/store/apps/details?id=org.wikipedia) installed, it opens with a search for the words. Tap the article you want.
  The language is the one set in that app.
- Without it, the browser opens. It goes straight to the article with that title, or shows what a search finds if there is none. This is the
  Wikipedia in the language of the tablet.

To come back, go back or switch to this app. The words are still selected, so you can mark them or add a note.

Quotation marks, commas and other punctuation around the words are left out, and so is the hyphen of a word that is split between two lines. Wikipedia
takes at most 300 characters. With more selected, a tap on the W only tells you so. Looking words up needs an internet connection, and sends only the words
you selected to Wikipedia.

### Translate text

[Select the text](#select-and-copy-text), a word or whole sentences, and tap the Chinese character with an A at the right end of the bar. The translation takes the
place of the bar. Scroll it if it is long. The two sheets beside its first line copy it and close it, and the cross closes it without copying. The words stay selected.

<figure>
<img src="assets/images/translation.png" width="1184" height="1584" loading="lazy" alt="A page in German with a selected sentence in white on black, and a panel above it with the German sentence, an arrow and the sentence in English, each with a loudspeaker before it, an icon to copy the translation, the buttons From: German and To: English, and the words By Offline Translator.">
<figcaption>A translated sentence, over the page</figcaption>
</figure>

First choose what translates, in **Settings**, under **Translation**:

| Service | What it needs | How it works |
| --- | --- | --- |
| **Offline Translator** | The free app, from [F-Droid](https://f-droid.org/packages/dev.davidv.translator/) or with [Obtainium](https://github.com/ImranR98/Obtainium), and in it the languages you read and the one you translate into | It translates on the tablet, without a connection. Nothing is sent anywhere |
| **Google Translate** | The [app](https://play.google.com/store/apps/details?id=com.google.android.apps.translate) | It opens in its own app, with the text you selected. To come back, go back or switch to this app |
| **Claude** | An [Anthropic API key](#ask-claude-to-fill-in-the-details) and an internet connection | It is sent the text you selected and up to 500 characters on each side of it, which can tell what the words mean |

- A service you can't use is grey, and says what it needs. Until you choose one, the first of the two apps that is installed is used. Claude is used only when you choose it.
- **Translate into** sets the language. It is the tablet's until you change it. Google Translate has its own setting for this, in its app.

With Offline Translator and Claude, the panel over the page also has these:

- **From** is the language of the text, which the app finds out with the help of the words around it. That goes wrong at times, above all for a foreign word in a text: the panel can
  then say that it looks like the language you translate into already. Tap **From** and choose the right language, and the text is translated again. The next text you select has its
  language found out again.
- **To** is the same setting as **Translate into**.
- Both lists begin with the languages you chose last. All the others follow in alphabetical order.
- The loudspeakers read the text or its translation aloud, with the voices of Offline Translator, even when Claude translates. A tap on a black one stops it. They are grey without that app,
  or while there is nothing to read. Each voice has to be downloaded in that app first, as each language does. If one is missing, a message below **From** and **To** says so, and the underlined **Offline Translator** in it takes you to its list.

The icon in the bar is grey when no service can be used, when there are no words in the selection, or when it has more than 5,000 characters.

> **What Claude costs.** Each translation is one request to Claude Opus 5.5, billed to your key's account. If you close the panel while Claude is translating, the
> request may still be finished and billed. So is a request for text that turns out to be in the language to translate into already, and each change of language is a new one.

In Obtainium, add Offline Translator by its address: `https://github.com/DavidVentura/offline-translator`.

### Read Markdown and HTML files

Markdown and HTML files are [one text that scrolls](#scroll-or-turn-pages), or are laid out in pages like an EPUB. You can search them, change their
[text size and fonts](#change-the-text-size-of-epubs) and [mark their text](#mark-text-in-epubs) in the same way. **Contents** lists their headings.

- **Menus, sidebars and footers of HTML pages** are left out, so a saved web page opens at its article, as [Reader View in Firefox](https://support.mozilla.org/en-US/kb/firefox-reader-view-clutter-free-web-pages)
  does. Readers' comments and lists of other articles are left out too, where the app can tell what they are. When it isn't sure what the article is, it shows the whole page. The file itself never changes.
  [To see the whole page](#show-the-whole-page), set **Show** in the **Layout** settings.
- **Pictures** are shown when they are inside the file, or beside it in the library folder where the text says they are, for example
  in a folder called `pictures`. **Add files**, sharing and watch folders copy only the document, so copy its
  pictures into the library folder yourself, with a file manager. If you move a document to another folder, move its pictures too. The app shows PNG, JPEG, GIF and
  WebP pictures. In place of others, such as SVG files, it says *[image]*.
- **Wide pictures in HTML pages** are made smaller to fit the text, and so are the boxes that a page puts around text and pictures. 
- **Wide tables in HTML pages** are made to fit too. Their columns get narrower, their pictures smaller, and long addresses and numbers break. If that isn't enough, the table gets
  smaller text, but never too small to read. A table with very many columns, such as one for each day of a month, can still run off the page, and tables inside other tables can
  overlap. Tables that fit stay as they are.
- **Nothing is loaded from the web.** Pictures and styles that a page would fetch from there are left out, and so are scripts, forms, sound and video.
- **Markdown** can have tables, task lists, footnotes and code, as on GitHub
  ([GitHub Flavored Markdown](https://github.github.com/gfm/)). Formulas and diagrams are shown as they are typed.
- **Formulas in HTML pages** are shown when the page has them as [MathML](https://developer.mozilla.org/en-US/docs/Web/MathML), as Wikipedia's do, and so
  are the ones in EPUBs. A long one goes on in the next line. One with a fraction, a root or a sum is a drawing, so you can't select or search it.
- **Long lines of code** go on in the next line, so that nothing runs off the page.
- **Links** can't be tapped.

#### Show the whole page

If something is missing from an HTML page, show the bars, tap the **Layout** icon (a page with lines of text) and set **Show** to **Whole page**. **Article** leaves the menus out again. Each
file keeps its own setting. **Show** is greyed out for a page that the app found no article in, or that has nothing around it to leave out.

- You stay at the same place in the text when you change it, and text you marked stays marked. Marks in a part that is left out are kept, and show with the whole page.
- Search and **Contents** go by what is shown, and so does the percentage or the number of pages. **Ask Claude** always reads the article.

### Scroll or turn pages

EPUBs, Markdown and HTML files can be read in pages or as one long text that scrolls. An EPUB opens in pages, and a Markdown or HTML file as one long text. To change it,
show the bars, tap the **Layout** icon (a page with lines of text) and set **View** to **Pages** or **Continuous**. Each file keeps its own setting, and you stay at the
same place in the text when you change it. In **Continuous**:

- **Drag** the text up or down with a finger. Flick it to go further, and touch it to stop.
- **Tap near the right side** to go down almost a screen, and near the left side to go back up. **>** and **<** in the bar at the bottom do the same.
- The chapters of an EPUB follow each other, so you can scroll from the end of one into the next.
- **Pinch** with two fingers to zoom in. A double tap in the middle goes back. To move only up and down while zoomed in, [lock the direction](#move-in-one-direction-only).
- The bar at the bottom, **Contents** and the list of matches show a **percentage** instead of a page number. There are no page thumbnails, so the four squares are greyed out.

A few texts are too long to scroll: Markdown and HTML files of more than 600,000 characters (about 600 pages), and EPUBs with a single chapter as long as that. They
only open in pages, and **View** is greyed out for them. The length of the whole EPUB doesn't matter.

### Change the text size of EPUBs

These settings are for Markdown and HTML files too.

Show the bars. An EPUB has two icons for how it looks, each with its own settings. The page above them shows
each change as you make it. While the app works on it, the foot of the screen says **Laying out…**

The **Aa** icon is for the text size and fonts:

| Setting | What it does |
| --- | --- |
| **Text size** | Minus and plus go from 50% to 250%. Pictures change size with the text |
| **Original fonts** | A switch. While it is on, the book is in its own fonts, and the settings below it are greyed out |
| **Serif** | The font for serif text: **Crimson Text** or **Arizona Flare** |
| **Sans serif** | The font for sans serif text: **Inter** or **Arizona Sans** |
| **Monospaced** | The font for code and other text in fixed-width letters: **0xProto** or **Nimbus Mono** |
| **Font style** | **Original** keeps the book's mix of fonts. **Serif** or **Sans serif** puts everything but code in that font |

A book can mix all three kinds of font. The ones you choose are used wherever it asks for that kind, or names a
common font that it doesn't include, such as Arial or Courier New. Fonts that come inside the book stay, unless
**Font style** replaces them. While **Original fonts** is on, your choices are kept for when you turn it off. The
Arizona fonts are the tablet's own, so they are offered only where the tablet has them.

Text in scripts that a font doesn't cover, such as Hebrew, Arabic, Chinese or Japanese, is shown in another font
that does. Hebrew and Arabic run from right to left. Vertical Japanese text is shown in horizontal lines, and pages
always turn from left to right.

The icon next to it, a page with lines of text, is for the layout:

| Setting | What it does |
| --- | --- |
| **Show** | HTML files only: the **Article** without the page's menus, or the [**Whole page**](#show-the-whole-page) |
| **View** | **Pages**, or **Continuous** to [scroll through the text](#scroll-or-turn-pages) |
| **Original layout** | A switch. While it is on, the alignment and line spacing are the book's own, the margins are narrow, and the three settings below are greyed out |
| **Alignment** | **Natural**, lined up at the side where reading starts (left for English, right for Hebrew or Arabic) with the other edge uneven, or **Justified**, with both edges straight and long words hyphenated |
| **Margins** | The white space around the page, instead of the book's own: **Narrow**, just wide enough for the circles of [notes](#add-a-note-in-an-epub-markdown-or-html-file), **Medium** or **Wide**. With **Medium** and **Wide**, the drawer of tools fits beside the text |
| **Line spacing** | The same throughout the book: **Compact** (1.2 times the text size), **Comfortable** (1.5 times) or **Spacious** (1.8 times) |

Words are hyphenated by the rules of the book's language. If the book doesn't say which language it is in, its
text is justified without hyphens, and so are languages such as Hindi and Thai. Many Markdown and HTML files don't
say it either, so for them the app goes by their most common words. It can tell English, French, German, Italian,
Portuguese, Russian and Spanish, and adds no hyphens when it isn't sure. **Justified** leaves headings, code and tables as they are.

<figure>
<img src="assets/images/layout.png" width="1184" height="1584" loading="lazy" alt="The Layout panel under the page of a book, with View, Original layout, Alignment, Margins and Line spacing.">
<figcaption>The <strong>Layout</strong> settings, with the page above them</figcaption>
</figure>

When you are done, tap the cross or the page. The app then lays out the whole book again, which can take many
seconds for a very long one, with a bar at the foot of the screen that shows how far it is. Settings you used before with the same book are quicker. The number of pages changes, but the book stays at the same place in the text, also
when you turn the tablet. Text you marked stays marked.

Each book keeps its own settings, also when you move or rename it. A new one starts in **Pages**, with **Original
fonts** and **Original layout** on. When you turn them off, it starts with Crimson Text, Inter and 0xProto, and with
**Justified** alignment, **Medium** margins and **Comfortable** line spacing. Markdown and HTML files start with **Natural** alignment
instead. A book whose alignment you chose keeps it.

Where a chapter starts with a picture of a large first letter that the book puts at the left of its text, the text goes around it, in
pages and in **Continuous**. If the text is too large for that, it starts at the foot of the picture or below it. The app has to find out which words fit
beside each letter, so a book with many of them takes a little longer to open the first time, and after each new setting.

### Files that need special handling

- **Password-protected PDFs** ask for their password each time you open them. The eye in the box shows what you typed.
- **EPUBs** have no fixed pages, so you can [change their text size](#change-the-text-size-of-epubs). You can
  [mark their text](#mark-text-in-epubs), but not write on them.
- **[Markdown and HTML files](#read-markdown-and-html-files)** work like EPUBs.

## Writing and marking

You can write on PDFs and mark their text. In EPUBs, Markdown and HTML files you can
[mark the text](#mark-text-in-epubs), but not write. For more room, or to write about those, use a [notebook](#notebooks).

### Open the drawer of tools

Show the bars and tap the **Tools** icon, an upright bar with a pencil across it, under the cross at the top left. It is there for every document, and turns white on black.
The tools slide down from it, in a drawer that floats over the side of the page. To close the drawer, tap the cross
at its foot, or the icon again.

- The drawer stays open when you hide the bars, so you can write with the whole page in sight. It closes when you go to the page thumbnails.
- The arrow above the cross moves the drawer and its icon to the other side of the screen, away from the hand you write with. The app remembers the side for every document.
- From top to bottom it has the [tools](#the-tools), undo and redo, that arrow and the cross. While you search, it moves down below the search bar.
  With the tablet on its side, a PDF has no room for the cross while you search.

### Write and erase

Write on the page of a PDF or a notebook with the pen. It always writes, or erases, also while the drawer of tools is closed. Turn pages with a finger: a tap of the
pen leaves a dot. A PDF or a notebook opens with [calligraphy](#the-tools) in a medium line. To write in another way, [open the drawer](#open-the-drawer-of-tools). While the pen is near the screen,
the page, the drawer and the bars ignore your hand. Lift the pen away, and your fingers work again at once.

To erase, pick the [eraser](#the-tools), or hold the pen's side button with any tool,
and draw over what you want to remove. A circle shows the area being erased: every line or mark it
touches goes, whole. Zoom in to erase more finely.

This works on anything you wrote with this app, also on earlier days. Notes made in other apps are left
alone.

The pen writes only on the page. A line that runs off the page is cut at its edge, and one that starts
beside the page draws nothing.

### Draw a straight line

With calligraphy or handwriting:

1. Draw a line, and keep the pen still at its end without lifting it. After half a second, the line turns straight.
2. Still without lifting the pen, move it to make the line longer or shorter, or to turn it. When the line is nearly level or upright, it
   becomes exactly that.
3. Lift the pen to leave the line there.

Only a line that is already nearly straight changes, so you can rest the pen at the end of a letter or a circle. A calligraphy line gets thicker or
thinner as you turn it, as the nib keeps its angle. With the n that grows, a straight line is as thick everywhere as the one you drew was on average.

### The tools

[Open the drawer](#open-the-drawer-of-tools) to find these four icons one under the other. The one in a black circle is selected: it is what the
pen does now. A PDF opens with calligraphy. Tap another icon to switch to it:

- **Calligraphy**, a letter n, writes like a flat nib that you always hold at the same angle: the line is thin going up to the
  right and thick coming down. Its preferences set how thick it gets: fine, medium or bold, however hard you press. The fourth,
  an n that grows, goes from fine to bold the harder you press. You can [calibrate it](#calibrate-the-calligraphy-pen).
- **Handwriting**, an ink stroke, writes with the pen. Its preferences set the width of the line: fine, medium or bold.
- **Text marking**, an A, [marks text](#mark-text). Its preferences set the style: highlight, underline, strike out or squiggly.
- The **eraser** removes writing and marks. Its preferences are three dotted circles, for a small,
  medium or large area. Its icon has the circle too, or a short arc for the small one. The side button erases with the same size.

<figure>
<img src="assets/images/tools.png" width="1184" height="1584" loading="lazy" alt="A PDF with the drawer of tools at the left. Text marking is selected, its four styles show beside it, and a line of the page is highlighted.">
<figcaption>The drawer of tools, with the preferences for marking text</figcaption>
</figure>

Tap the selected icon to see its preferences beside it. They go away as soon as you pick one, and the
icon changes with it, so you can see how each tool is set.

To put the preferences away without changing anything, tap the same icon once more, or the middle of the page.
The tool stays selected.

Below the tools, the curved arrows undo and redo your changes since you opened the
document. They only change what you can see, so they are grey when the next change to undo or redo is on another page. Go back to
that page to use them again. If you have changed something elsewhere since, undo that first, where you made it. In a text that scrolls,
the change has to be on the screen. They are also grey when there is nothing to undo or redo.

### Calibrate the calligraphy pen

With the n that grows, the line follows how hard you press. To fit that to your hand:

1. In **Settings**, under **Calligraphy pen**, tap **Calibrate**.
2. Write five strokes in the **Light** box, and five in the **Firm** box, as you do in a document. Use the pen: a finger can't tell how
   hard it presses.
3. Tap **Save**. If light and firm are too close to tell apart, the app says so. Write the firm ones again, pressing
   harder. A new stroke in a full box empties it first.

A light stroke like yours is now as thin as the fine nib, and a firm one as thick as the bold one. Try it in the box under
**Try it here**; **Clear** empties it. What is already in your documents doesn't change. **Use the default** goes back to the pressure the app came with.

### Mark text

Tap the A in the [drawer](#open-the-drawer-of-tools), then draw the pen over the words. To change the style, tap the icon again and
pick the A that is marked the way you want: highlighted, underlined, struck out or with a squiggly line. To go back to writing, tap the ink
stroke or the letter n.

You can also [select the text](#select-and-copy-text) with a finger first and tap the A in the bar beside it, which marks it in the same style.

Highlights are yellow in the file, and light grey on the DC-1's screen. Marking needs real text: a page
that is only a scanned image cannot be marked, but you can still write on it.

### Mark text in EPUBs

An EPUB has text marking and the eraser, but no handwriting or calligraphy, so you can mark its text but not write
on it. Until you pick one of the two, the pen does the same as a finger: it turns pages, and selects words when you hold it on them. Marks belong to the words, so they stay in place when the text size changes or you turn the tablet. The
app keeps them, and the EPUB file itself doesn't change, so other apps don't show them. The book's picture in
the Library shows them too, if they are on the page you left it on. A mark needs at least
one letter or digit: one on a row of asterisks alone disappears again.

Markdown and HTML files work the same way.

If another app changes the text of one of these files, the marks and comments go to where their words are now. A single short word is told from others like
it by the words around it. If the words of a mark are no longer in the text, or those around a short word were changed too, the app can't be sure where the
mark belongs, and doesn't show it. It isn't deleted: put the earlier version of the file back, and it shows again. Until then it is at the end of the [list of marked passages](#the-passages-you-marked).

### Comments

A comment is a few typed words about part of a text. In a PDF it is kept in the file itself, so other PDF apps show it too. In an EPUB, Markdown or HTML file,
only this app shows it: the file doesn't change, and the app keeps the comment with its words, whatever the text size.

1. [Select the words](#select-and-copy-text) and tap the speech bubble in the bar that points at them.
2. Type the comment and tap outside its box. It is saved by itself, and the words get a thin outline. In a PDF, a small speech bubble is at their end. In the other files, a
   circle with a speech bubble is beside them in the margin.
3. To read it, tap the bubble, the circle or the words. To change it, tap its text. A tap outside its box saves the change and closes it. Until then, the curved
   arrow at the top right puts the words back as they were when you opened it. The bin with a cross below that removes the comment with its outline, and a black
   bar offers **Undo** for 5 seconds. A comment without words is removed too. Selecting the
   same words again and tapping the bubble opens the comment they have.

<figure class="wide">
<img src="assets/images/comment.png" width="1184" height="700" loading="lazy" alt="A box with a typed comment over the page. At its right are a curved arrow and a bin with a cross.">
<figcaption>A comment, with the arrow that undoes the changes and the bin that removes it</figcaption>
</figure>

The eraser leaves comments alone: only the bin removes one. A highlight on the same words is separate, and stays when the comment goes. The bubble is only on the
screen, as each app shows comments in its own way. In the PDF, a comment is a highlight that looks like an outline, and some apps may show it in yellow.

Comments made in other apps show too, with their author and any replies, but you can only read them here. A PDF in a folder where the app can't change files is also
only for reading.

### Notes and comments in one place

Show the bars and tap the notepad with a speech bubble, at the far right. A bar opens under it:

| Icon | What it does |
| --- | --- |
| A page with a plus | Adds [a note for the page](#add-a-note-for-a-page) |
| A page with a chain | [Links pages of the notebook](#link-a-page-of-the-notebook-to-other-pages) to this page |
| A page with a number | The notes for this page. Opens the only one, or a list of them |
| A speech bubble with a number | The [comments](#comments) on this page. Shows the only one, or a list of them, beside the bar |
| Lines of text with bars and a number | The passages marked on this page: highlighted, underlined, struck out or with a squiggly line. Shows a list of them. Tap one to select it on the page, to copy it or to add a note about it |
| An eye | Hides all notes and comments, or shows them again |
| An arrow to a line | Moves this bar to the other side |
| A cross | Closes the bar |

An icon with a number is black while its list, or the only comment, shows. Tap it again to close that, or tap another one to go straight
to what it has. When the text [scrolls](#scroll-or-turn-pages), the lists are of what is on the screen. Handwriting is not in this list of passages, and neither are marks on a scanned page, as
there are no words under them. The [list of the whole document](#the-passages-you-marked) has both.

This bar is always at the other side from the [drawer of tools](#open-the-drawer-of-tools). When you move one, the other changes sides too, with their
buttons. You can have both open at once. In a notebook the button is grey, as it doesn't have this bar. What there is to do with its pages is in [All pages](#add-move-and-remove-pages).

The eye hides the circles, the dotted lines and your comments with their outlines, in this document only, until you tap it again. Your other marks and your
handwriting stay, and so do marks and note icons made in other apps, as they are part of the page. Adding a note or a comment shows them all again.

### The passages you marked

Every document has a list of everything you marked in it:

1. Show the bars and tap the **Contents** icon at the top right.
2. Tap **Marked passages** at the top of the panel.

<figure>
<img src="assets/images/passages.png" width="1184" height="1584" loading="lazy" alt="The panel at the right, with Marked passages in white on black beside Contents. Under the titles of three chapters are passages, highlighted, underlined, struck out or with a squiggly line, each with its page number. One has a comment below it.">
<figcaption>Everything marked in a book</figcaption>
</figure>

The passages are under the titles of their chapters and look as you marked them, with their comments below. The number is the page, or how far into the text it is when it
[scrolls](#scroll-or-turn-pages). Tap a passage to go to it. Comments aren't listed while the eye in the [bar for notes and comments](#notes-and-comments-in-one-place) hides them.

In a PDF, the list also has what was marked in other apps, and what has no words to show:

- **Notes on page 12** is for everything written by hand on that page. These are not the notes in the document's [notebook](#notebooks).
- **Marked on page 12** is for marks on a scanned page, made in another app.

A long PDF with marks on hundreds of pages can take some seconds to list. The list grows meanwhile.

In an EPUB, Markdown or HTML file, if the words of a mark are no longer in the file, or are in a part that isn't shown, they are at the end, under **Not found in the text**.

### Saving

There is no save button. In a PDF, your writing is saved into the file when you turn the page, when you pause for a
while, about once a minute if you write on without a pause, when you open **Details** or close the document, and when you leave the app or the screen turns
off. A comment is saved at once. Rotating the DC-1 keeps your writing, and undo still works afterwards. The bar at the bottom says **Saved** or **Not saved yet**, under the
page number.

In an EPUB, Markdown or HTML file, marks are kept in the app and saved about a second after you make them.

Handwriting and marks in PDFs are stored as standard PDF annotations, so other PDF apps can show them.
Each piece of writing keeps the date and time you wrote it, to the minute.

## Notebooks

A document can have a notebook: pages to write on, in a PDF of its own. Some are notes about one or more pages of the document, or about
words in it, and the others are for anything you like. The document itself doesn't change. Every
kind of document can have one, and a document has one at most. You can also [import a PDF](#import-a-pdf-as-a-notebook) of your library with notes you made elsewhere.

### Make and open a notebook

Show the bars. The selector at the right of the toolbar has a book for the document and a notepad for its notebook, and the black one is open. Tap the
notepad. The first time, this makes a notebook with one blank page. It is kept once there is something in it: if you leave it without
writing, adding a page, changing its [style or size](#page-style-and-size) or [importing a PDF](#import-a-pdf-as-a-notebook), the document has no notebook, as before.

When the page you are reading has [notes](#add-a-note-for-a-page), the notepad has their number at its corner, and a tap goes to the first of them. Otherwise, a
tap opens the notebook where you left it.

Tap the book to go back to the document, on the page where you left it. The cross at the top left closes either of them, and you are in the list that you
opened it from. To go to the page or words that a note is about, tap the chain at the bottom right of the note, and then one in the list. The title, author and date at the top are the document's in both, and so are the star, **Status** and **Details**.

In a notebook you have the same [tools](#the-tools) as in a PDF, and start with calligraphy. The document and its notebook each have their own undo.
Everything is [saved](#saving) by itself, also when you go from one to the other. You can [search](#search-in-a-document) for
what is printed on the pages of a notebook, such as pages of an imported PDF and the headings of notes, but not for handwriting.

In the Library and in Browse, a document with a notebook has a small notepad at the bottom left of its picture. Tap the notepad to go straight to the notebook, or anywhere else to open the document. In
the [compact view](#compact-view), it is after the title. To make a notebook, open the document.

<figure>
<img src="assets/images/notebook.png" width="1184" height="1584" loading="lazy" alt="A page of the notebook with handwriting, headed Page 4 and the title of the document. The notepad at the top is black. At the bottom right is a chain.">
<figcaption>A note for page 4 in the notebook</figcaption>
</figure>

### Switch with the bars hidden

The book and the notepad can also float over the page, in a small bar of their own, so that one tap takes you from the document to its notebook or back:

1. Show the bars and tap the four squares, in the document or in its notebook.
2. Turn on **Floating switch between document and notebook**, above the pages.

It is off at first. The app remembers it for each document, together with its notebook. When a text [scrolls](#scroll-or-turn-pages), its four squares are grey, so
turn it on in the notebook. A notebook without a document doesn't have it.

- The bar shows while the other bars are hidden, on every page, and they stay hidden when you tap it. It goes away while they show, as the toolbar has the same
  selector, and while words are selected.
- The notepad has the number of [notes](#add-a-note-for-a-page) for the page, but a tap always opens the notebook where you left it,
  and makes one if there is none. To go to a note for the page, use the notepad [in the toolbar](#make-and-open-a-notebook).
- Drag it with a finger to put it anywhere on the screen. It is at the bottom right at first, and in the same place in every document and notebook. If the drawer of
  tools or the bar for notes and comments opens over it, it moves to the other side until that closes.
- While you write, mark or erase, it turns faint when the pen comes close to it, and you can write through it. It is only on the screen, not in the file.

<figure>
<img src="assets/images/floating.png" width="1184" height="1584" loading="lazy" alt="A page that fills the screen, with a small bar at the bottom right: a book in white on black, and a notepad with the number 1 at its corner.">
<figcaption>The floating switch, on a page with a note</figcaption>
</figure>

### See the document through the page

At the bottom left of a page of the notebook is a slider, between a book and a notepad. Slide it towards the book to see the document through the
page, for example to write beside its lines. The further you go, the darker the document and the fainter your notes, with the lines or dots of the page. Halfway you
can read both, and even at the book your notes stay in sight. The pen writes as faint as the rest. It is only on the screen: the file keeps your writing black. Slide it
all the way back to the notepad, at the right, for plain paper and black notes.

Behind a note is the page or the words that it is about, and behind any other page, the place where you left the document. When you zoom in on the
notebook, the document behind it stays as it is. Where the document is wider than the page of the notebook, such as a book with the DC-1 on its side, it
shows beside it too. The slider stays where you put it, also when the bars are hidden, until you close the document.

The slider is grey when the document can't be shown, for example because its password hasn't been typed. If the page that a note is about [has changed](#what-a-note-says), the bar says so in place of the slider. A [notebook without a document](#notebooks-without-a-document) has none.

<figure>
<img src="assets/images/through.png" width="1184" height="1584" loading="lazy" alt="The same page of the notebook, with the text of page 4 in grey behind the handwriting, which is dark grey, and the slider in the middle.">
<figcaption>The same note, with the slider halfway</figcaption>
</figure>

### Notebooks without a document

For notes that aren't about a document, make a notebook on its own. Tap **New notebook**, the black button with a notepad and a plus, in the **Library** view
or in **Browse**. It goes in the folder that is open. From **Browse**, it goes in the folder that you last had open in **Library**. The title of the window says which, with the
folders it is in, such as **New notebook in Papers / Tides / 2026**. When that is too long for the window, an ellipsis stands for the folders in the middle.
To keep it with your [other notebooks](#find-your-notebooks), open **Notebooks** first. In the Trash the button is grey.

The app asks for the title and suggests the day, such as **Notebook, 29 December 2026**, with a number for others in the same folder. Type another title, which replaces it, or leave it.
Then press Enter on the keyboard to make the notebook, or tap **Cancel**.

<figure>
<img src="assets/images/new-notebook.png" width="1184" height="1584" loading="lazy" alt="A window called New notebook in Papers over the folder. It has a box for the title, with Notebook, 1 January 2027 in it and selected, and below it only Cancel.">
<figcaption>The title of a new notebook</figcaption>
</figure>

It opens on a blank page like the [last one you picked](#page-style-and-size). It stays in the library when you close it, also if you write nothing in it.

It is a document of your library like any other, in **Browse** too. You can search for its title, make it a favourite, tag it, move it, rename its file or remove it. These are different:

- Its row has a notepad and its number of pages. It has no reading status or progress, so **Browse** doesn't count it under any status.
- Its file is called after its title, without characters that a file name can't have, and with a number if another file in the folder has that name. To change the title later, tap
  **Details**, which has only the title and the keywords. **Fill in details** leaves these notebooks out.
- [Its pages](#add-move-and-remove-pages) are about nothing else, so they have no plus sign for another note, no slider and no links. **Import PDF** adds the pages of a PDF at the end, with
  **Undo** for 10 seconds.
- The bin on its only page moves the whole notebook to the Trash, with **Undo**.

Only a notebook that was made in the app can get new pages in this way. You can also [make it the notebook of a document](#import-a-pdf-as-a-notebook), as with any other PDF.

### Import a PDF as a notebook

A PDF with notes from another app or tablet can be the notebook of a document. Its pages start without links to the document. You can write on them, move them and
[link](#link-a-page-of-the-notebook-to-other-pages). Nothing is printed on them.

Open the notebook with the notepad in the selector of the toolbar. Tap the four squares to see all its pages, and **Import PDF** on [the last sheet](#add-move-and-remove-pages).
Tap the PDF in the list, which shows the PDFs of your library by folder, with the
**Inbox** at its top, and **Notebooks** below it if you keep any there [without a document](#notebooks-without-a-document).

- **In a new notebook, with nothing in it yet**, the PDF takes the place of the blank page.
- **In a notebook with something in it**, choose **Add 12 pages**, or however many there are, to copy them to the end of the notebook, with **Undo** for 10
  seconds. Or choose **Replace it**, which moves the one you had to the Trash. If that was a PDF kept in its folder, it stays there as an ordinary PDF.

To import a PDF from elsewhere, [add it to the library](#adding-documents) first. A PDF in grey can't be imported: it has a notebook of its own, or is the notebook of another
document, and a line under its title says which. When a PDF becomes the notebook, the app asks what to do with it:

- **Move to Notebooks** moves it from its folder to the other notebooks. It is no longer in the list of documents.
- **Keep it there** leaves the file in its folder. The row of the PDF has a notepad with the title of the document, and tapping
  it opens the notebook.

It doesn't ask this about a [notebook without a document](#notebooks-without-a-document) that is in **Notebooks**, which becomes the document's at once.

What is special about a PDF kept in its folder:

- What you write in the notebook is written in that PDF, and new pages go at its end.
- It isn't renamed, moved or deleted with its document, but stays its notebook when you rename or move either of them.
- In **Notebooks**, its row has a folder and says where the PDF is. A crossed-out chain takes the place of the bin. It ends the link, and the PDF is
  an ordinary one again.
- If it has [contents](#go-to-a-page-by-chapter) of its own, it keeps them, and your notes come after them.
- Deleting the document for good leaves it in its folder as an ordinary PDF. To delete it too, tick the box in the question.
- If another app changes its name or place, or deletes it, the app says so when you open the notebook, unless it can tell where the PDF is now. **Find the PDF** lets you choose it again in the library, and **Unlink**
  ends the link.

A PDF that has a password or is damaged can't be imported.

### Add a note for a page

When a page of a PDF has no room for what you want to write, give it a note: a blank page in the notebook that belongs to that page.

- In the [bar for notes and comments](#notes-and-comments-in-one-place), tap the page with a plus. This adds a note for the page you are on and goes to it. If the document has no
  notebook yet, this makes it. For more room for the same page, tap the plus sign under the note in [All pages](#add-move-and-remove-pages).
- On a page with notes, the notepad in the selector of the toolbar shows how many. Tap it to go to the first one. To choose one from a list, tap the page
  with the number in the bar for notes and comments.
- To go from a note to its page, show the bars, tap the chain at the bottom right, and tap **Page 42**, or whatever its number is.

To go between a document and its notebook with the bars hidden, turn on the [floating switch](#switch-with-the-bars-hidden). It shows the number of notes too.

### Add a note about certain words

[Select the words](#select-and-copy-text) and tap the page with a plus in the bar that points at them. The note starts with a copy of the words.

The words get a dotted line under them, also when they are highlighted. The line is only on the screen, not in the file. Tap the words to open
their note. For a PDF with a password, the note doesn't have the copy, as notebooks have no password.

### Add a note in an EPUB, Markdown or HTML file

These files have no fixed pages, so a note there belongs to words. It stays with them when you change the text size, the margins or the view, or turn the
tablet.

- To add a note about certain words, [select them first](#add-a-note-about-certain-words).
- The page with a plus in the [bar for notes and comments](#notes-and-comments-in-one-place) adds a note about the first words on the screen. For
  more room about the same words, tap the plus sign under the note in [All pages](#add-move-and-remove-pages).
- Each note has its own small circle with a notepad, in the margin beside the first line of its words, and moves with the text. Tap it to open the note.
  Notes about the same words share a circle, with their number on it, which opens the first of them. For a note added with the plus, the circle is
  beside the line that was the first on the screen.
- In the **Continuous** view, a circle stops at the edge of the screen, or below the bars, for as long as some of its words show. Then it fades out, and it
  fades in when they come back.
- The circles are in the margin at the right, or at the left while the drawer of tools is open at the right. While the bar for notes and comments is open, they
  are hidden, and the bar has the notes that show. They are hidden while words are selected too. While you mark or erase, those near the pen
  turn faint, and you can mark through them.
- To go from a note to its words, show the bars, tap the chain at the bottom right, and tap the words. The page they are on opens, or in the **Continuous** view, the text around them.

### Link a page of the notebook to other pages

A page of the notebook can be for several pages of a PDF. It is in the notebook once, and opens from each of them.

- **From the document**: in the [bar for notes and comments](#notes-and-comments-in-one-place), tap the page with a chain. The pages of the notebook show, each with a
  box. Tick those for the page you are reading, and tap **Save**. A page without links becomes a note, and a note keeps the links it has. To link pages to certain
  words, [select them](#select-and-copy-text) and tap the same icon in the bar that points at them.
- **From the notebook**: show the bars and tap the chain at the bottom right. It lists the pages that this one is linked to. Tap the plus sign above them to see the
  pages of the document from the one you are reading, with a tick for each that is linked. Tick others and tap **Save**. For a page without links, the chain shows the
  pages of the document at once.
- To unlink a page, take its tick away in either place. Without any links, it is no longer a note. It stays in the notebook with what is written on it.
- In **All pages**, the line under a note says which pages it is for, such as **Note for 3, 5 and 7**. With more than three pages, it says the first two and how many
  more there are.
- In an EPUB, Markdown or HTML file, you link and unlink from the document. The page with a chain is there for the first words on the screen, and removes the
  links of a page to any words that show.

The line at the top of a note follows its links, such as **Pages 3, 5 and 7**. A page that had no such line stays without, so that nothing is printed over what you wrote.

### Open or add a note with a button

A button of the DC-1, such as the Action or the Walkie-Talkie button, can open the app and, while you read, switch between the document and its
notebook, where it opens or adds a note. Set it up once, in the tablet's own settings:

1. Go to **Key Mapper**.
2. Choose a button, and how to use it: press, hold or double-press.
3. Set that to **Open app**, and choose Daylight Library.

While you read, the button opens the note for the page, or adds one if there is none. In an EPUB, Markdown or HTML file, that is a note about words on
the screen. Use it again to go back to where you were. From a note with several links, that is where you left the document. A note added with the
button is removed when you leave it if you wrote nothing on it and didn't change its style or size, so a press by mistake leaves nothing behind.

In **All pages**, the button goes to all the pages of the other one: from the document to its notebook, and from the notebook to its document. It adds no
note there. If the document has no notebook yet, this makes an empty one, as the notepad in the toolbar does, and it is removed when you leave it with
nothing in it. A text that [scrolls](#scroll-or-turn-pages) doesn't have **All pages**, so there the button goes from those of its notebook to where you
left the text. A notebook without a document has nowhere to go, and a message says so.

When Daylight Library isn't open, or is behind another app, the button opens it or brings it to the front, and adds nothing. **Settings** has these steps
too, under **Button for notes**.

### What a note says

The number of the page and the title of the document are printed at the top of a note, so you can tell what it is about in any app. For a note about
words, that is the heading they come after and the title, with a copy of the words below, beside a black bar. A long passage is cut after about a third of
the page. If the note is about words in Chinese, Japanese or another script the printed font doesn't have, the copy is left out.

If another app adds pages to the PDF or removes some, the notes move along with their pages when you next open the document or its notebook. When a page
can't be found any more, its note keeps the old number, and the bar at the bottom says **The page has changed**, or for a note with several links, **One of the links has changed**. For a PDF with a password,
this only happens when you open the document.

If another app changes a Markdown or HTML file, or an EPUB, the app looks for the words again when you open it, and the note moves along with them. When
it can't find them, the note keeps its old place, and the bar at the bottom says **The words have changed**.

### Page style and size

A page of the notebook can have lines, dots or squares to write on, and lie on its side or be smaller. Show the
bars and tap the sheet with lines at the right of the toolbar. What you pick is for the page you are on. Tap anywhere else, or the icon again, to close it. On the sheet
that comes after the last page, it is for the next new page. In a large notebook, such as one with a scanned book in it, this can take a moment, and a message says so.

The five little pages are the styles. The one with the thick outline is in use. From left to right:

| Style | What is on the page |
| --- | --- |
| **Blank** | Nothing |
| **Ruled** | Lines 8 mm apart |
| **Cornell** | Lines 8 mm apart for notes, a column for cues at their left, and room for a summary at the bottom |
| **Dotted** | Dots 5 mm apart |
| **Grid** | Squares of 5 mm |

Below them are two selectors:

- **Which way up**: an upright page, or one that lies on its side, for wide drawings and tables. Turn the tablet to see that one as large as it can be.
- **Size**: **A4**, **A5** or **Screen**. A5 is half of A4. Screen fills the screen of the DC-1, with nothing beside the page. On these two, the lines are as far apart
  on the screen as they are on paper. An A4 page is larger than the screen, so there they are closer together.

<figure class="wide">
<img src="assets/images/page.png" width="1184" height="648" loading="lazy" alt="A page of a notebook with squares. The sheet with lines at the right of the toolbar is black. Below it are five little pages with different lines, and two selectors.">
<figcaption>The style and size of the page</figcaption>
</figure>

Both are grey if the page has writing, as some of it could end up outside a smaller page. The style can always be changed.

- What is written on a page stays as it is. To go back, tap the style it had before.
- New pages, notes and notebooks get the last style and size you picked, the same way up. Another note added with the plus sign is like the one before it. Until you pick any, they are blank, upright A4 pages.
- On a note, the style starts below what is printed at its top.
- The lines are part of the page, so other apps show and print them. The eraser doesn't touch them.
- Pages of [an imported PDF](#import-a-pdf-as-a-notebook) can have a style too, but keep their size. The lines are drawn over the page like a pencil on paper, so they also show on
  a scan, and what is printed there stays as black as it was. On a page much larger than A4, such as a slide, they are further apart, so that they look the same on the screen.
  **Blank** takes them off again. On a dark page they can hardly be seen.
- A PDF that was [kept in its folder](#import-a-pdf-as-a-notebook) gets the lines in its own file, as it gets your handwriting. Take them off before you unlink it, if you
  don't want to keep them.

### Add, move and remove pages

The pages are in the order you made them, whatever page of the document they are for. New pages and notes go at the end.

To see all pages, tap the four squares, which are for **All pages**. After the last page is a sheet that isn't one yet:

- **Add page** adds a page at the end.
- **Import PDF** [adds the pages of a PDF](#import-a-pdf-as-a-notebook).

You can add a page while you write too: go on from the last page, and the same sheet comes. To go back without a new page, swipe or tap the arrow to the left.

What you can do with the pages that are there:

- Under each page is its number, and below that what it is for, such as **Note for page 12**, if it is a note.
- To move a page, hold it with a finger or the pen until it comes loose, and drag it to its new place. The others make
  room. A black bar offers **Undo** for 5 seconds. Near the top or the bottom of the screen, the pages scroll.
- The plus sign under a note adds another page after it for the same page or words of the document. Other pages don't have it.
- The bin with a cross under a page removes it with what is written on it, also when it is linked to several pages. A black bar offers **Undo** for
  10 seconds. After that the page is gone. When there is only one page left, removing it deletes the whole notebook, so the app asks first, and this can't
  be undone. You are then in the document, which stays, and tapping the notepad makes a new notebook. A [PDF kept in its folder](#import-a-pdf-as-a-notebook) isn't deleted: the app offers to unlink it.
  A [notebook without a document](#notebooks-without-a-document) goes to the Trash instead.

### Go to a page by chapter

A notebook has its own **Contents**, made from the table of contents of its document. Show the bars and tap the **Contents** icon at the top right. Your notes are
under the chapters and sections they are for, in the order of the document, wherever they are in the notebook. The number at the right is the page of the notebook.

<figure>
<img src="assets/images/contents.png" width="1184" height="1584" loading="lazy" alt="The contents of a notebook. Spring, Summer and Autumn are chapters, with sections below them and notes for pages below those. The note that is open is white on black. At the end are Other pages.">
<figcaption>The contents of a notebook</figcaption>
</figure>

- Only chapters and sections with something in the notebook are there. Of a longer table of contents, only the two topmost levels are used.
- A note linked to pages in several chapters is under each of them.
- Notes one after the other for the same page or words are together, as the first of them.
- Pages without a link are at the end, under **Other pages**. If no page of the notebook has a link, there are no contents, and the icon is grey.
- If the document has no table of contents, the notes are in one list, in the order of the document.
- The notebook of a PDF with a password has no contents, as a notebook has no password to protect them.
- It changes with the notebook, for example when you add, move or link a page. When the table of contents of the document changes, the notebook follows the next time you go to
  it from the document.

The contents are ordinary PDF bookmarks in the file of the notebook, so other apps show them too. An
[imported PDF](#import-a-pdf-as-a-notebook) that has contents of its own keeps them, and the notes come after them, under **Notes**. If you unlink a PDF that was kept in its folder,
**Notes** is removed from its contents, but the pages stay.

### Find your notebooks

**Notebooks** is near the top of the **Library** view once there is one, or always if you turn on **Always show the Notebooks** in **Settings**,
below the library folder. It lists every notebook of a document by the title of that document, and between them those
[without a document](#notebooks-without-a-document) that you put there. Those have a notepad beside their number of pages, and **⋮** with the same actions as in a folder.
**Move to folder** takes one from there to a folder, or from a folder to **Notebooks**. Notebooks without a document in other folders are listed in those folders.

The star beside a notebook of a document adds the document and the notebook to your [favourites](#favourites). It is grey if the document is not found. The bin moves only the notebook to the Trash, and
**Restore** there gives it back to its document. Going back from a notebook you opened here returns to this list. If you go on to its document and leave
from there, you are in the document's folder.

A notebook follows its document when you rename it or move it to another folder. While the document is in the Trash, its notebook isn't listed, and
**Restore** brings back both. Deleting the document for good deletes the notebook too. A [PDF kept in its folder](#import-a-pdf-as-a-notebook) does none of this.

**Document not found** means that the document is no longer in the library, for example because another app moved it out. You can still open
the notebook. When the document is back in the library folder, the two are together again.

The files are in a hidden folder called `.notebooks` in the library folder, with the same folders inside as the library. The notebook of
`Papers/Paper Bridges.pdf` is `.notebooks/Papers/Paper Bridges-notebook.pdf`. Those without a document that you keep in **Notebooks** are in another hidden folder, `.free-notebooks`. Any PDF app can read it.

## Titles, authors and tags

Tap **⋮** beside a document and then **Details**, or **Details** at the top right of the bars while reading, to see and change what is known about
it: title, authors, publication date, DOI, ISBN and keywords. Nothing changes until you tap **Save**.
An empty box such as **DOI** has a made-up example in grey. It goes away as you type.

<figure>
<img src="assets/images/details.png" width="1184" height="1584" loading="lazy" alt="The Details screen: the file's name, the title, the authors and the publication date, DOI and ISBN.">
<figcaption>A document's <strong>Details</strong></figcaption>
</figure>

The details are saved inside the PDF or EPUB, so they travel with the file.
**Cancel**, or Android's Back, drops what you typed. If the file cannot be read, there is only a cross.

A Markdown or HTML file is never changed. The app reads its details from the top of the file: the front matter of
Markdown (the lines between two rows of `---`), or its first heading if there is no title there, and the `<title>` and
`<meta>` tags of HTML. What you change is kept in the app. It stays with the file when you move or rename it, and is in both
types of [backup](#make-a-backup), but other apps don't see it.

Tap the **i** beside *Title*, *Authors*, *Publication* or *Keywords* to see what the file itself holds for
it: each field under its own name, such as `Info /Author` or `dc:creator`, with its value as stored. It
shows the file as it was when you opened Details, not what you have typed since.

### Authors and dates

- Write each author on a row of their own, as *Surname, Forename*. Names already in your library
  that match are listed below the box as you type, whether you start with the surname or the forename:
  *Ada Fenwick* finds *Fenwick, Ada*. Tap one to use it.
- Write dates as `1963`, `2024-05` or `2024-05-17`.
- A DOI or ISBN that is not valid has to be corrected or cleared before you can save. An
  ISBN keeps the hyphens you give it, such as `978-0-262-03384-8`.

### Tags

Tags are what the **Browse** sidebar is built from. There are four main kinds:

| Kind | What it is for | Example |
| --- | --- | --- |
| Area | The broad field | `area/biology` |
| Topic | A specific subject | `topic/machine-learning` |
| Form | The kind of document | `form/article` |
| Version | The stage of a scholarly article | `version/vor`, the version of record |

Tap **+** under a kind to open a search box there. Below it are all the tags of that kind you already use,
in a list that scrolls and gets shorter as you type. Tap one to add it, and the box is ready for the next.
To add a new one, type it and tap the **+** beside the box. The cross closes the box. A tag that no other
document has is marked **NEW**, and similar ones are pointed out, so that you do not end up with two tags for the
same thing.

The box at the bottom, **Add another tag or keyword**, searches all your tags and plain keywords at once.
Type two letters or more to see every match below it, closest first, with its kind at the right: *Topic*, *Place*
or, for a plain keyword, *Keyword*. Tap one to add it. The **+** beside the box adds what you typed instead,
such as `place/cambridge` or a new keyword.

In both, capitals, accents, hyphens and the order of the words don't matter: *learning machine* finds
*machine learning*. In the box at the bottom, type `topic/` first to see topics only.

### Ask Claude to fill in the details

[Claude](https://www.anthropic.com/claude), Anthropic's AI model, can read the start of a document and
suggest its details. This is optional and needs your own Anthropic API key.

To set it up:

1. In **Settings**, under **Claude**, tap **Claude Console** and create a key there.
2. Paste the key into the box. It is saved as soon as you tap anywhere else or close **Settings**.
3. Tap **Check key** to see if it works. This saves the key too.

Until there is a key, a document's **Details** has a line in place of the button. Tap it to go straight to
the box in **Settings**.

The box shows a saved key as its first and last few characters with circles between them. To replace
the key, type a new one in the same box. To remove it, tap the cross in the box. While you are typing, the
cross clears only what you typed.

To use it:

1. Open a document's **Details** and tap **Ask Claude to fill in**.
2. Go through the suggestions. Each shows the current value beside the new one. Untick a change to leave
   it out. Long lists of new tags scroll.
3. Tap **Apply**, check the result and tap **Save**.

> **What is sent, and what it costs.** Each request sends Anthropic the file's name, the text of its
> first five pages, any lines with a DOI or ISBN from the next ten, the current details and the tags in
> your library. If those first pages have almost no text, as in a scan, it also sends images of the first
> two. Requests are billed to your key's account. Nothing is sent unless you tap this button,
> **Send** in [Fill in many documents](#fill-in-many-documents), or [Translate](#translate-text) while Claude is chosen for it.

The key is stored encrypted on the tablet. It is never part of a backup.

### Fill in many documents

Claude can also fill in the details that are missing across the library, or in one folder, or correct the ones
that are there. This needs the same API key.

1. In **Settings**, under **Library maintenance**, tap **Fill in details**.
2. Turn off any detail you don't want filled in. To work on one folder, tap **Choose folder**,
   and turn off **Include subfolders** to leave out the folders inside it.
3. To correct details as well, turn on **Replace existing details**. See [below](#replace-existing-details).
4. Choose how to check what Claude finds: **One by one**, as each answer comes in, or **All at the end**.
5. Below that are the documents that lack one of those details. Tap a document to leave it out, or tap
   the box above the list to select or deselect all.
6. Tap **Ask Claude**. The app says how many documents it will send and about what that costs. Tap **Send**, and
   keep the app open until it finishes. A list shows how far each document is.
7. Untick a change to leave it out, then tap **Save**. Only then are the files changed. When it is done, close the screen with
   the cross.

- Only empty details are filled in, unless **Replace existing details** is on.
- Each document is one request, and what is sent is the same as [above](#ask-claude-to-fill-in-the-details). A document
  that lacks only a DOI or ISBN is not sent.
- The cost shown is an estimate, at about $0.03 a document. That is what 12 real PDFs cost on average with
  Claude Opus 5.5 in December 2026. Long tag lists and scanned pages cost more.
- **Stop** sends no more documents. What Claude found so far is kept for you to check.
- If you close the screen before you save, the answers are still there the next time, so you don't pay for them
  twice. **Discard** drops them.
- Documents that Claude was asked about before, and that still lack something, start deselected.
- At the end, the app lists the documents that could not be read or saved, and why.

#### Replace existing details

With this on, the list has every document, not only those that lack something. For example, to correct the ISBNs,
turn off everything but **DOI and ISBN**, then turn on **Replace existing details**.

- Every selected document is sent and paid for, also when it turns out that nothing
  needs to change, or that it has no ISBN.
- When you check what Claude found, **Now** shows the value the document has, above the one that would replace it.
- An ISBN that was saved without its hyphens gets them back, if the document prints them.
- Tags are only added. The ones a document has stay.
- It is off again the next time you open the screen.

## Backing up and moving

All of this is in **Settings**.

### Make a backup

1. Under **Backup**, choose what goes in:
   - **Documents**: all the documents in your library, and any other files in its folder. On at first.
   - **Inbox**: incoming documents, still in the Inbox. On at first.
   - **Trash**: removed documents, still in the Trash. Off at first.
   - **Password**: protects the backup with a password. Off at first.

   The notebook of a document goes in, or is left out, with its document.
2. Tap **Back up** and pick where to save it, outside the library folder, for example on a USB drive.
3. Keep the app open until it finishes. A locked backup takes longer.

If you pick an older backup to replace, the app makes the new one first and only then puts it in its place, so a crash or a
flat battery while it is made leaves the older one as it was. This needs free space on the tablet for a second copy of the backup. Without it, the older backup is
written over directly, so choose a new name if you want to be sure to keep it until the new one is finished. **Cancel** is grey while the older
backup is being replaced. If that is interrupted, the app keeps the finished backup and puts it in place the next time it opens. If it
can't, for example because the USB drive is not there, it tells you once and keeps trying for a week. Then back up again, to a new file.
In one rare case it says nothing: if the tablet restarts just as the replacing begins, the older backup can stay as it was and the
new one is dropped, so back up again after such a restart.
Replacing an older backup takes at least 15 seconds, as Android needs that long to remember that the app may write to the file.

A backup is one ZIP file, of one of two types:

- **With documents**, to keep your library safe or move it to another tablet. It holds the files, the [notebooks](#notebooks), your reading
  statuses, To Read list, favourites, pages and dates, the zoom and locks you left each document with, the settings of each EPUB, Markdown and HTML file and the marks and comments in it, the details you gave Markdown
  and HTML files, and the app's own settings, such as how Browse is sorted, the [calligraphy pen's pressure](#calibrate-the-calligraphy-pen)
  and [what translates](#translate-text).
- **Without documents**, a small file with only the reading statuses, To Read list, favourites, favourite folders, pages and dates, the zoom and locks you left each document with, the settings of each
  EPUB, Markdown and HTML file, the marks and comments in it, the details you gave Markdown and HTML files, and how Browse is sorted. It has no notebooks, and no handwriting or marks from PDFs, which are in the files. Use it when
  the files are already safe elsewhere, for example to set up a second tablet that holds the same documents. It can't
  bring back a lost document. **Inbox** and **Trash** are greyed out, as they don't apply.

Neither type holds your [watch folders](#watch-folders) or the API key.

### Lock a backup with a password

Turn **Password** on and type one twice in the boxes below it. It needs at least 12 characters, and
**Back up** stays off until both boxes match. The eye in a box shows what you typed in that box.

- **Use a long password**, such as four or more unrelated words. The ZIP format makes each guess quick to try
  ([WinZip AES notes](https://chromium.googlesource.com/external/github.com/nmoinvaz/minizip/+/2.7.1/doc/winzip_aes.md)),
  so its length is what protects the backup.
- **Keep it somewhere safe.** Without it, nobody can open the backup, and there is no way to recover it.
- **File names and sizes can still be seen** without the password. What is in the files can't.

### Restore a backup

In a new installation, the app first asks for the library folder:

1. Tap **Choose a folder** and pick one with nothing in it, not even empty folders.
2. Tap **Restore from a backup** and pick the ZIP file. The files are put into that folder.
3. When it finishes, tap **Restart now**.

If you already have a library, tap **Restore** in **Settings** and pick the backup. The app works out what it
holds:

- **With documents:** tap **Choose an empty folder** and pick one. It becomes the library folder. When it
  finishes, tap **Restart now**. The backup replaces the statuses, To Read list, favourites, pages, EPUB settings
  and the app's own settings on this tablet. The files in the old library folder are left where they are.
- **Without documents:** it updates the library you have. The app shows what it found before it changes
  anything. If a document has a different status, page or EPUB settings on this tablet, you choose which to
  keep.
  Favourites, marks and comments in EPUBs, Markdown and HTML files, and documents on the To Read list, are added to the ones you have.
  So are favourite folders that hold a document in this library.

While a backup with documents is being restored, **Stop** ends it. The library stays as it was, and the files restored so far stay in the folder you picked.

If the backup is locked, the app asks for its password first. A wrong password changes nothing.

Restoring leaves the watch folders on this tablet as they are, also when an older backup names others. On a new
tablet, or after installing the app again, add them in **Settings**.

Backups from older versions of the app work too, and so do the files that **Export reading data** made.

### Clean up old records

When another app moves, renames or deletes files in the library folder, or after you change the library folder,
the app can still hold the reading statuses, favourites, pages, dates and marks of documents that are gone. It removes them by
itself after 30 days. To do it now:

1. Under **Library maintenance**, tap **Clean up**. The app checks the library folder first, and stops if it can't be read.
2. Read what it found. If a file is only missing for a while, tap **Cancel** and put it back first.
3. Tap **Clean up** to remove the old records.

No files are deleted. Documents in the Trash keep their records until you delete them there.

### Change the library folder

Tap **Change folder** and pick another one.

- If it has no documents, **Move** takes the library there, and **Start new** begins an empty one.
- If it already holds documents, **Merge** brings the library into it, and **Start new** begins one with only what is there.

The new folder can hold other files too. The app says how many the Library won't show.

"Moving" makes copies: the files in the old folder stay until you delete them yourself. Only the documents in the
library and their notebooks are copied, and not the pictures beside Markdown and HTML files. If the old folder has other files, the app counts them and names a few before you
decide, so you can copy them yourself. If the new folder has Markdown or HTML files of its own, the app
[asks about them](#add-markdown-and-html-files-that-are-in-the-library-folder) afterwards.

## When something goes wrong

### The app can no longer reach the library folder

When the library folder cannot be read, the app says so as it opens, and why:

- **The app no longer has permission to use the folder.** Tap **Choose folder** and choose the same folder again.
- **The folder was renamed, moved or deleted.** Give it its old name and place back, and the library opens again by itself.
  If the documents are in another folder now, tap **Change folder** and choose that one.

When you choose another folder, the app looks for your documents in it, and says how many it found before you tap **Use this
folder**. It knows them by their place in the folder, by their size and date, or by their contents. Those it finds keep their
keywords, status, page, dates, highlights and comments, and their place in your favourites. Their notebooks stay with them if the
hidden folder `.notebooks` is in the new folder too, and the app says how many are not there. One kept in its folder counts as a document. Those it does not find leave the library. No
files are moved or changed.

**Back up** first saves what the app knows about your documents, without the documents themselves, as a
[backup without **Documents**](#make-a-backup) does. You can skip it.

### A document is missing

[Search for it](#search-the-library), which covers every folder and the Inbox, and look in the **Trash**.
If the file is in the library folder but not in the app, tap **Rescan** in **Settings**.

### A folder is refused as the library folder

The message says why. Either Android does not let the app write to it or read all of it, or it is inside the
current library folder or holds it. Pick another folder.

### Details cannot be saved

Check the DOI and ISBN for a warning. If the message says that the app cannot write to the file, choose
the library folder again in **Settings**.

### Ask Claude does not answer

Tap **Check key** in **Settings**, and check the Wi-Fi connection.

### Text is not translated

- **The icon is grey**: in **Settings**, under **Translation**, choose a service that can be used.
- **Offline Translator has no pack or no voice for a language yet**: tap the underlined **Offline Translator** in the message and download the language of the text, and the one you translate into. Then come back and tap **Try again**, or the loudspeaker.
- **Offline Translator cannot tell which language this is**: this can happen on a page with few words, or in languages that are much alike, such as Danish and Norwegian. Choose it with **From**, in the panel.
- **The line under the translation says "but into" another language**: that is the default language of Offline Translator, which its older versions use for a language they don't have. Update that app.
- **"This looks like English already"**, or another language: if the text is in another one, choose it with **From**. If it is right, choose another language with **To**.

### The app closes by itself

The next time you open it, the app shows a report of what went wrong, before it opens the library. To have the fault fixed, tap **Copy**, then
**Report it on GitHub**, and paste the report in the new issue. You need a GitHub account, and anyone can read what is posted there. **Share** gives the
report to another app instead. The app sends nothing by itself.

The report says which version you have, what kind of tablet it is, which screen and kind of document were open, at which page, and where in the
app's code it stopped. It has no titles, file names, notes or text from your documents, and all of it is on the screen before you copy it. Where
an error's own message could name a document, the report says that it was left out.

**Open the library** goes on as usual. You can see the report again in **Settings**, under **Problems**, with **Last crash report**.

The report also covers most of the times when the app stopped answering and Android closed it. Android does not always keep the details of those, and
then the report says so.

### Something else goes wrong

If something does not work as it should but the app stays open, open **Settings** and tap **Make a report**, under **Problems**. This report says how the app is
now: some of its settings, how many documents there are, and the last errors since it was opened. It has nothing from your documents either. Copy it, and
write in the issue what you did and what happened.

## About this app

Daylight Library is free software under the
[GNU Affero General Public License](https://github.com/alfonsomunozpomer/daylightlibrary-releases/blob/main/LICENSE),
version 3 or later, and comes with no warranty. Each
[release](https://github.com/alfonsomunozpomer/daylightlibrary-releases/releases) has its source code beside the app, in a file
whose name ends in `app-source.zip`. The version you have, and the libraries it uses, are
listed under **About** at the end of **Settings**, with links to the licence and to the page of the release you have, with its notes
and its source code.

This is an independent project. It is not made by or connected with Daylight Computer.

The Wikipedia 'W' icon™ is a trademark of the Wikimedia Foundation and is used with the permission of the Wikimedia Foundation. We are
not endorsed by or affiliated with the Wikimedia Foundation.
