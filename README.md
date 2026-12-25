<div align="center">

<img src="pictures/spark.svg" width="96" alt="">

# Spark

**A quiet web browser for Windows.**<br>
Your tabs in a column, the page in front of you, and nothing else in the way.

[**Download for Windows**](https://github.com/myfriend20248-prog/spark/releases/latest) · Windows 10 and 11, 64-bit · Free

<img src="pictures/new.png" width="860" alt="A new tab in Spark: tabs in a column on the left, and a search field over a sea of moving dots">

</div>

## What it does

**Tabs that stay out of the way.** Down the side, across the top, or as icons only. Pin them, group them, keep work and home in separate spaces, or drag one out to make a window and into another window to join it.

**Two pages side by side.** Drag a tab onto a page, or press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd>.

<img src="pictures/split.png" width="860" alt="Two articles side by side in Split View">

**Ads and trackers blocked from the start.** Add your own rules and filter lists, or leave a site alone.

**One field for everything.** An address, a search, an open tab or a command: type it in the same place.

**Tabs that are just there.** A tab you left rests, and is back when you click it, without loading again.

**Passwords kept on your PC.** Encrypted in more than one layer, tied to your Windows account, and shown only after Windows Hello or your password. Spark has no account and no sync.

**And the rest.** Extensions, private tabs, a reader, dark pages for sites that have none, video in a floating window, downloads that resume, developer tools beside the page (<kbd>F12</kbd>), and bookmarks, history and passwords brought over from your other browser.

<img src="pictures/themes.png" width="860" alt="Settings, Themes: backgrounds for a new tab">

## Install

1. Download **Spark-Setup** from the [latest release](https://github.com/myfriend20248-prog/spark/releases/latest) and open it.
2. Windows may say it protected your PC, because Spark is not signed with a paid certificate. Choose **More info**, then **Run anyway**.
3. Press **Install**. Spark is added to the Start menu and opens.

The setup offers to show Spark as one app in Task Manager. That adds Spark's own certificate to your PC, so Windows asks for permission. It also lets Windows close Spark's data folder to other programs. Spark works without it too.

Rather not install? Take the **zip** and open `Spark.exe`. That copy does not update itself.

## Updates

An installed Spark looks here once an hour, fetches a new version quietly and checks its signature before it uses it. **Update ready** then appears by your tabs: press **Restart**, or simply go on, and it is there the next time you open Spark. To be asked first, turn off *Install updates on its own* in Settings › About.

Versions before 1.8.0 cannot do this yet. Run the newest setup once, and your tabs, history and passwords stay.

## Your data

Tabs, history, bookmarks, settings and passwords stay on your PC, in `%LOCALAPPDATA%\Spark`. Passwords and sign-ins cannot be read on another PC, or after Windows is reset: export your passwords first (Settings › Passwords).

Looking for updates tells GitHub what any download does: your IP address and that Spark asked.

## Remove it

Windows Settings › Apps › Spark › Uninstall. Your data stays unless you tick the box.

## Questions

**What do I need?** Windows 10 or 11, 64-bit, and the Microsoft Edge WebView2 Runtime, which is part of Windows 11 and of an up-to-date Windows 10.

**Is there a Mac or Linux version?** Not of this one.

**How do I check a download?** Each release lists the SHA-256 of its setup. In a terminal: `certutil -hashfile Spark-Setup-1.8.0.exe SHA256`.

## Thanks and licence

Spark for Windows is based on [Search](https://github.com/driceroland/Search) for macOS by Office Commun, and is under the [MIT licence](LICENSE). It includes the [Public Suffix List](https://publicsuffix.org) (MPL 2.0); the zip lists everyone else whose work is in it. This page holds the downloads, not the source code.

Spark is not connected with other products of the same name.
