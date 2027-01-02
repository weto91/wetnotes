# What is new

[Español](CHANGELOG.es.md)

## 0.8.0

### Language servers

- Go, PHP and Bash are built in, with nothing to install: suggestions, help, errors, go to definition, usages and renaming.
- Go checks types, imports what is missing and formats. Bash formats too. PHP says where a semicolon is missing.

### Fixes

- When the word is already complete, Enter breaks the line instead of accepting the suggestion.
- Every icon shows its description when you rest the mouse on it. On Windows, many did not.
- With a narrow window, the minimize, maximize and close buttons stay in sight.

## 0.7.0

### Search box

- Move it by its header, even outside WetNotes, in its own window. It stays where you leave it.
- Double-click its header to send it back to its place.

### Plugins

- Turning Git off and on no longer shows the old pull requests plugin twice.

## 0.6.0

### Document map

- What you search for and the words you mark show up in color on the map too.

### AI assistant

- Ask it in the chat to change the file: it shows you the changes and applies them only if you accept.
- It always replies in the language you write in.
- The instructions the model reads can be edited.
- The list of models is shown in full and filters as you type. If a model fails, you see the reason the service gives.

### Git

- GitHub pull requests are in the Git panel. The separate plugin is no longer needed.

### Remote servers

- Move through the folders with “.” and “..”, or go to a path.
- Your weterm servers are in the list and open in its explorer.

### Tasks

- Add a line or a selection from the right-click menu or the panel, and remove them, without touching the document.

## 0.5.0

### In English and Spanish

- WetNotes uses the language of Windows. Change it in Preferences › Appearance.
- The plugins are in both languages too.

### Microsoft Store

- WetNotes is ready to be installed from the Store.

## 0.4.1

### New icon

- The W of WetNotes, with the pen that writes it. It looks as big as the others in the right-click menu.

### License

- WetNotes has a license: MIT with visible attribution, the same as weterm.
- The list of component licenses now includes the grammars that color the code.

## 0.4.0

### Nothing gets lost

- What you type while a file is being saved no longer counts as saved.
- The hex editor and the file comparison ask before closing with changes, however you close them.
- The last thing you type in the visual editor is always included when you save.
- If "Save as" fails, the tab keeps its previous file.

### Safer

- Before running anything that comes inside a folder (its ESLint, its Git configuration…), WetNotes asks whether you trust it.
- Lua plugins can no longer bring programs or styles, which got around their isolation.
- The API client no longer leaves keys from headers, parameters and forms in the settings file, and removes any that were there.
- Links in code help and in the preview open in your browser.

### More reliable

- The file comparison follows changes to the document while you have it open.
- Docker and Kubernetes, Linked notes and Pull requests always show the last thing you asked for.
- The debugger console no longer breaks accented letters.
- Fixes from linters and spelling also show up in "Quick fixes".

### New icon

- A sheet with something typed and something written by hand, from the same family as weterm.

### Plugins

- Before each release, the plugins you already have are checked against it.

## 0.3.0

### Themes

- The same ones as weterm: Classic, Snow, Mist, Neon, Lavender, Sunset, Earth, Ocean and Forest, or whichever matches your system.
- Your own theme comes from five colors. A palette copied from weterm works here.

### New plugins

- Mermaid, SVG, JSON tree, CSV table, Hex editor, Decoder and Format converter.
- Pull requests, Remote servers (SFTP, FTP and S3), Docker and Kubernetes, and API client.
- Languages, More grammars and Debugger.
- AI assistant, Spelling and Linked notes.
- Git: a graph with branches you can drag, compare two commits, search by author, file or code, and reorder commits.

### Plugin manager

- Every plugin has screenshots that show how it works.
- Plugins can add views, formatters, languages and ways to open files.

### Clearer

- Binary files no longer open as text without a warning.
- Everything that talks to the network lives in a separate program, downloaded only if a plugin needs it.

## 0.2.0

### Editor

- Command palette, and Go to anything: files, functions, lines and text.
- Tree-sitter: more precise colors, and selection of the function, the class or the contents of the braces.
- Mark lines with a regular expression to copy, invert or delete them all together.
- Macros that also record searches and replacements.
- Color marks to follow words and identifiers.
- File comparison with the VS Code engine.
- Smart suggestions for JavaScript, TypeScript, Python, HTML, CSS and JSON.

### Plugins

- A manager to search, install several at once, update or install from a ZIP.
- Git, Tasks, Logs, Word count, Insert and Tables.

### Settings

- A preferences screen with search and a shortcut editor.
- Everything in one file next to the program, which you can export and import.
- "Edit with WetNotes" in the Windows right-click menu.

## 0.1.0

### First version

- Tabs come back when you reopen it, including what you had not saved.
- Tab groups, and an archive to bring them back.
- The Notepad++ languages, detected automatically.
- Editing several lines at once, line tools, hashes and encodings.
- Markdown and HTML preview, and a visual editor.
