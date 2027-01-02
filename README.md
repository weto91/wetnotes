<div align="center">

<img src="imagenes/icono.png" width="96" alt="">

# WetNotes

**A fast text and code editor that never loses what you write.**

Notes, code, data and logs in one window.<br>
For Windows, in English and Spanish.

[![Version](https://img.shields.io/github/v/release/weto91/wetnotes?label=version&color=2f6690)](https://github.com/weto91/wetnotes/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/weto91/wetnotes/total?label=downloads&color=2f6690)](https://github.com/weto91/wetnotes/releases)

[**Download**](#download) · [What it does](#what-it-does) · [Plugins](#plugins) · [What is new](CHANGELOG.md) · [Español](README.es.md)

<img src="imagenes/en/markdown.webp" alt="WetNotes with a Markdown note on the left and its preview, with a diagram, on the right">

</div>

## Download

| Windows 10 and 11 | |
|---|---|
| **With an installer** | [wetnotes-windows-setup.exe](https://github.com/weto91/wetnotes/releases/latest/download/wetnotes-windows-setup.exe) |
| **Nothing to install** | [wetnotes-windows-portable.exe](https://github.com/weto91/wetnotes/releases/latest/download/wetnotes-windows-portable.exe) |

The installer doesn't ask for administrator rights. Every version, with its checksums, is in [Releases](https://github.com/weto91/wetnotes/releases).

### The first time you open it

WetNotes doesn't have a paid signature, so Windows warns about an unknown publisher: click "More info" and then "Run anyway".

## What it does

- **You lose nothing.** Whatever you had open, saved or not, is still there when you come back.
- **Tabs in groups** with a name and a color, which you can archive and bring back.
- **Go to anything** (`Ctrl+P`): files, functions, lines and text in the same box.
- **Multiple cursors**, column selection, macros and line tools.
- **Suggestions, errors and go to definition** in TypeScript, JavaScript, Python, PHP, Go, Bash, HTML, CSS and JSON, with nothing else to install.
- **Compare** two files side by side and move changes from one to the other.
- **Search with regular expressions**, mark whole lines and follow words with colors.
- **Preview** for Markdown and HTML, with a visual editor.
- **Nine themes**, plus one with your own colors. They are the same ones as in [weterm](https://github.com/weto91/weterm-terminal).

## Plugins

`Ctrl+Shift+X` opens the plugin manager. Every plugin has screenshots that show how it works, and you can install several at once.

| | |
|---|---|
| <img src="imagenes/en/git.webp" alt="Git history with its branches"> | <img src="imagenes/en/api.webp" alt="The API client with a response"> |
| **Git**, with a branch graph, and GitHub **pull requests** | **API client**: REST, GraphQL, WebSocket and gRPC |
| <img src="imagenes/en/csv.webp" alt="A filtered CSV table"> | <img src="imagenes/en/debugger.webp" alt="The debugger stopped at a line"> |
| **CSV table**, with filters and sorting by column | Step-by-step **debugger** |

There are also Mermaid diagrams, SVG, a JSON and YAML tree, a hex editor, format conversion, SFTP, FTP and S3, Docker and Kubernetes, spell checking, linked notes and an AI assistant that works with the model you choose. The full catalog, and the guide to write your own (in Spanish), are in [wetnotes-plugins](https://github.com/weto91/wetnotes-plugins).

## Your data is yours

No account and no telemetry. The only thing WetNotes checks online on its own is whether plugins have new versions, and you can turn that off in Preferences. Plugins that use the network only talk to the services you set up. The [privacy policy](PRIVACY.md) has the details.

## Something broken or missing?

[Tell me here](https://github.com/weto91/wetnotes/issues/new), in English or Spanish. Include your version (*Tools › About WetNotes*) and what you were doing. Leave out passwords and private data.

This repository holds the downloads, this documentation and the issues, not the code. The licenses of the components inside WetNotes are in [THIRD-PARTY.txt](THIRD-PARTY.txt).

## License

[MIT with visible attribution](LICENSE): use it, change it and share it for anything, also to sell it. If you put it, or part of it, in another application, that application must show its users my name, **Álvaro Rubio Adán**, and a link to this repository.

## Author

Álvaro Rubio Adán, [github.com/weto91](https://github.com/weto91)
