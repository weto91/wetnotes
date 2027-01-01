# WetNotes privacy policy

Last updated: January 1, 2027. Leer en [español](PRIVACY.es.md).

**In short:** WetNotes doesn't collect anything about you. There is no account, no telemetry and no ads, and its author receives no data from you.

## What it keeps, and where

Everything stays on your computer:

- Your settings, your open tabs and their text, including text you haven't saved to any file.
- The plugins you install, their settings and the programs they need.
- The passwords and keys you give to a plugin, in the Windows credential store.

You can delete any of it in WetNotes, and the keys also in the Windows *Credential Manager*. If you got it from the Microsoft Store, uninstalling it removes its data, except those keys. Otherwise, delete the folder where you installed it and `dev.wetnotes.app`, in your user's data folder.

## Who it connects to

- **GitHub,** to show you the plugin catalog, download the ones you install and see whether they have new versions, twice a day at most. You can turn that check off in *Preferences › Sidebar and plugins*. It sends nothing about you, although GitHub sees your IP address, as with any visit.
- **The official downloads of other programs, on GitHub, npm or PyPI,** only if you ask it to install Git, a language server, a debugger or another tool for your code.
- **The sites named in your documents,** only if you open the preview of one that uses images or styles from the internet.
- **The services you set up in a plugin:** your servers, your APIs, GitHub for pull requests or the AI model you choose. The AI assistant sends that model what you ask and the text it works with, and nothing if you don't use it. What each service does with what it receives depends on its own policy.

WetNotes draws its window with Microsoft Edge WebView2, a Windows component covered by [Microsoft's privacy statement](https://privacy.microsoft.com/privacystatement). If you download WetNotes from the Microsoft Store, Microsoft handles that download under the same statement.

## Changes and questions

If this policy changes, the new one will be published here with its date. For any question, [open an issue](https://github.com/weto91/wetnotes/issues/new); please don't include personal data, because issues are public.
