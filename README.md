# Daylight Library

> [!IMPORTANT]
> [Read this first: the story of how this app came to be (unlike the rest of this repo, these are my words and no AI was used in this doc)](https://github.com/alfonsomunozpomer/daylightlibrary-releases/blob/main/STORY.md)

An Android app for the [Daylight Computer DC-1](https://daylightcomputer.com/) that keeps and reads a personal library:
PDF, EPUB, Markdown and HTML files, in one ordinary folder on the tablet.

**[Download](https://github.com/alfonsomunozpomer/daylightlibrary-releases/releases/latest)** ·
**[Manual](https://alfonsomunozpomer.github.io/daylightlibrary-releases/)** ·
**[Roadmap](ROADMAP.md)**

| Your library | Writing and marking | Browsing by tag |
| --- | --- | --- |
| ![The Library view, with folders, documents and their pictures](docs/assets/images/library.png) | ![A PDF with the drawer of tools open and a highlighted line](docs/assets/images/tools.png) | ![The Browse view, with reading statuses and areas in a sidebar](docs/assets/images/browse.png) |

The documents in the pictures are made up.

## What it does

### Keeps your documents

- **One folder of ordinary files.** The library is a folder that you choose, with its subfolders. You can open it with any other app, and changes made
  there show up in the library.
- **An Inbox for new documents.** Add files, share them from another app, or let the app watch a folder, such as one your
  browser saves to. It notices when a document is already in the library.
- **A Trash and Undo.** What you remove can be restored, and moving, renaming and removing can be undone.
- **Many at once.** Select documents to move, remove or add them to your favourites, or rename their files after their details.

### Helps you find them

- **Search** by title, author or keyword, ignoring accents and capitals.
- **Browse** by reading status, tag, author or format.
- **Keep track** of what is unread, being read and read, with dates, favourites and a To Read list.
- **See more** in the compact view, with one line for each document.

### Reads them

- **Made for the DC-1's screen:** black on white, large touch targets and little movement.
- **PDFs** open on the page you left, with search, contents and page thumbnails. The zoom can be locked, so that every page shows without its margins.
- **EPUB, Markdown and HTML files** can be read in pages or as one text that scrolls, with your choice of text size, fonts, margins and
  line spacing.
- **Saved web pages** open at their article, without the menus around it.
- **Words looked up or translated:** in Wikipedia, and with Offline Translator, a free app that works on the tablet, or with Google Translate or
  Claude if you choose one of them.

### Gives you notebooks

- **Notebooks of your own,** on blank, ruled, Cornell, dotted or grid paper. Each is an ordinary PDF.
- **Linked to your documents.** Every document can have pages of its own to write on, in a PDF kept beside it, so the document doesn't change. A note can belong to a
  page of a PDF, or to words in any format, and leads back to them.
- **At the press of a button.** Assign the DC-1's Action or Walkie-Talkie button to the app in the tablet's settings, and it opens Daylight Library from anywhere.
  While you read, it switches between the document and its notebook: to the note for what you are reading, or a new one, and back. The
  [manual](https://alfonsomunozpomer.github.io/daylightlibrary-releases/#open-or-add-a-note-with-a-button) has the steps.

### Lets you write

- **Handwriting and a calligraphy pen** in PDFs, with an eraser. They are saved in the PDF as standard annotations, so other PDF apps can show them.
- **In a PDF the pen writes and a finger turns the page.** There is nothing to switch on first.
- **Copy text, or highlight, underline or strike it out,** in every format: hold a finger on a word and drag.
  In EPUB, Markdown and HTML files the app keeps the marks, and the file doesn't change.
- **Comments** that you type on selected words, in every format.
- **Everything you marked in a document, in one list,** under its chapters.

### Looks after them

- **Titles, authors, dates and tags** that you edit are saved in the PDF or EPUB itself.
- **Claude can fill them in,** if you want. This needs your own Anthropic API key, and Anthropic bills you for it. Parts of
  your documents are sent to Anthropic only when you ask Claude for this or for a translation, and the
  [manual](https://alfonsomunozpomer.github.io/daylightlibrary-releases/#ask-claude-to-fill-in-the-details) says what.
- **Backups** of the whole library in one ZIP file, with a password if you like.

## Install and update

You need a Daylight DC-1. The app requires Android 13 or later and a 64-bit ARM processor, and has not been tried on other tablets.

**By hand:** on the DC-1, download the `.apk` file of the
[latest release](https://github.com/alfonsomunozpomer/daylightlibrary-releases/releases/latest) and open it. If Android asks, allow your
browser to install unknown apps. A newer version installs over the old one and keeps your library.

**With automatic updates:** [Obtainium](https://github.com/ImranR98/Obtainium) installs apps straight from GitHub and tells you
when there is a new version.

1. On the DC-1, install Obtainium from its [Releases page](https://github.com/ImranR98/Obtainium/releases).
2. In Obtainium, tap **Add App** and enter `https://github.com/alfonsomunozpomer/daylightlibrary-releases`.
3. Tap **Add**, then **Install**. If you already have the app from here, Obtainium updates that one.

Test versions (alphas, betas and release candidates) only show up if you turn on **Include prereleases** in the app's options in Obtainium.

Then follow [Getting started](https://alfonsomunozpomer.github.io/daylightlibrary-releases/#getting-started) in the manual.

## Source code and licence

Daylight Library is free software under the [GNU Affero General Public License](LICENSE), version 3 or later, and comes with no warranty.

Each [release](https://github.com/alfonsomunozpomer/daylightlibrary-releases/releases) has the app and, beside it, the complete source code of
that version in a file named `daylightlibrary-VERSION-app-source.zip`. The README inside says how to build it. The files that GitHub
adds to every release, called "Source code", hold only these pages.

Development happens in a private repository, so this one holds only the releases and these pages.

The app reads documents with [MuPDF](https://mupdf.com/), which is under the same licence. The other libraries it uses are listed
under **About**, at the end of the app's **Settings**.

This is an independent project. It is not made by or connected with Daylight Computer.
