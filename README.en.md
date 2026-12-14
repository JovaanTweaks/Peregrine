# Peregrine

[Español](README.md)

A fast, light browser for Windows, written in Rust. Dark interface, built-in ad blocker and a game mode that pauses page drawing while you're in another window.

**Version 0.2.20 · Early Access** (test version: it may have bugs)

## What it has
- Ad and tracker blocker with three intensities. It tries to go unnoticed on pages that detect blockers (it doesn't always manage to).
- The blocker uses public lists (EasyList and others), which Peregrine downloads from their authors and refreshes every few days.
- As soon as you switch tabs, the previous one is frozen: it stops using CPU and is right where you left it when you come back.
- Music: search YouTube songs, make playlists and keep listening while you browse. "Your usage" shows your statistics (saved only on your PC) and lets you import your Spotify history from the file Spotify gives you.
- Extensions from the Chrome Web Store (many work; those that depend on Chrome's own features may fail).
- Home page with cards you can choose and reorder.
- Automatic resolution: if you play with a stretched resolution, it raises it while you browse and gives yours back when you return to the game (off by default).
- Full tutorial inside the browser, which you can skip.
- Discord presence (off by default): shows on your profile what you are watching or listening to, with the title and the minutes. Needs desktop Discord and the Client ID of an application of yours. Not shown in incognito.
- Listening logger (off by default): a tray icon logs what plays on Windows (Spotify, browsers, players) and shows it in Music, "Your usage". Saved only on your PC.
- Game mode: pauses page drawing when another window is in front.
- Incognito window without your photo, name or bookmarks (extensions are optional there), pinned tabs, cinema mode (borderless) and find in page.
- Home page shortcuts: pick from popular sites or add your own, with their logo or your own picture.
- Split screen: two pages at once in the same window.
- Spaces: each one with its own tabs and its own accounts (for example, two Gmail accounts at the same time).
- Reading mode and read aloud with the voices installed in Windows.
- Permissions per site: choose which page can use the camera, microphone, location or notifications.
- Keyboard shortcuts you can change.
- In Spanish and English.
- Your tabs come back when you open it.
- Tab groups with name and color, and tabs on top or on the side.
- Capture of the visible part or the whole page.
- Performance panel: how much memory and CPU each tab uses, with a button to free it.
- Video speed control with shortcuts you can change, and picture in picture.
- AI assistant with your own local model (LM Studio or Ollama): that way, what you write doesn't leave your PC. You can also set up a cloud API with your key; in that case what you write goes to that provider.
- Bring bookmarks and extensions from Brave, Chrome and Edge.

## Download
In this repository's **Releases** section, download `Peregrine-0.2.20.exe` (2.2 MB).

It needs Windows 10 or 11 with the Microsoft Edge WebView2 Runtime (already included with Windows 11 and Edge).

SHA-256 of the file, to check that it wasn't altered:

```
69cb6e7653599485394a1363993cd1ea62c354e3ce98fcc9d619c147f0cefa71
```

## What it does and doesn't do (seriously)

It uses Microsoft Edge's engine (WebView2). That means the engine's security updates arrive through Windows, not through Peregrine, and that memory use is similar to other browsers with that engine: we don't promise it's the lightest, and it's worth measuring on your own computer.

It doesn't promise to be "safer" or "more private" than other browsers. What it does do: it blocks part of the ads and trackers (not all), cleans tracking parameters from links, doesn't save history in incognito windows and stores the cloud API key encrypted with Windows protection.

Automatic updates are verified with a SHA-256 code published on GitHub; the program is not digitally signed yet.

It's a test version (Early Access): it may have bugs. Don't use it as your only browser for critical things such as banking until you've tried it enough.

## Privacy: which connections it makes and how to check

Peregrine has no server of its own. There is no cloud account, no telemetry of ours, and nothing that receives your passwords, history or bookmarks. Everything is stored on your PC, in the `%APPDATA%\Peregrine` folder.

Connections the program makes by itself:

| Where | What for | When |
|---|---|---|
| `api.github.com`, `github.com` | Look for and download updates | On start and every 10 minutes |
| `suggestqueries.google.com` | Search suggestions | As you type in the bar or the home search box, also in incognito (can be turned off in Settings, Privacy) |
| `easylist.to`, `easylist-downloads.adblockplus.org` | Download the blocker lists | Only with the blocker on, every few days |
| `youtube.com`, `i.ytimg.com` | Search and play songs | Only if you use Music |
| `clients2.google.com` | Download an extension | Only when you add one from the Chrome Web Store |
| Sites you have open, in bookmarks or in home shortcuts | Get their logo | When showing their tabs or shortcuts (the best-known sites already come with the logo included) |
| `open-meteo.com` | The weather on the home page | Only if you choose a city |
| `ipwho.is` | Guess your city from the IP | Only if you click "Detect my location" and allow it |
| The AI API you set up | The assistant | Only if you set it up |

In addition, the Edge engine it relies on may connect to Microsoft on its own, like any browser based on it. And the pages you open, of course, make their own connections.

How to check it yourself:
- Open Windows Resource Monitor, Network tab, and see which addresses Peregrine connects to while you use it.
- Check the SHA-256 of what you downloaded. In PowerShell, in the download folder: `Get-FileHash .\Peregrine-0.2.20.exe`
- Upload it to an independent scanner, such as VirusTotal, before opening it. As it's a new, unsigned program, some antivirus may flag it as a precaution.
- Try it first in Windows Sandbox or a virtual machine, if you don't want to trust it right away.

## What you can't check today

- **The source code is not public.** Nobody outside can review what it does inside or rebuild it to compare. The checks above show how it behaves; they don't replace an audit.
- **The program is not digitally signed.** Windows SmartScreen or your antivirus may warn you the first time.
- **The SHA-256 has a limit.** It tells you the download arrived as published on GitHub. It doesn't prove who made it or that it's safe, because the code and the file are in the same place.

If any of these things matters to you, it's a valid reason to wait.

## License
All rights reserved. The source code is not public. See `LICENCIA.txt` and `AVISOS_TERCEROS.txt`.
