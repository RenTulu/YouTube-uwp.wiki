# How It Works

A look inside the app.

## The big picture

```mermaid
flowchart LR
    A["Xbox app<br/>UWP + WebView2"] -->|loads| B["youtube.com/tv"]
    A -->|injects before the page| C["patcher.js"]
    C -->|filters ads and Shorts| B
    C -->|asks for segments| A
    A -->|hash lookup| D[("SponsorBlock")]
    D -->|segments| A
```

- The app is a small **UWP** program with one page that hosts a **WebView2** web view.
- The web view loads the YouTube TV page, identifying itself as a smart TV.
- A script, `patcher.js`, is injected so it runs **before** YouTube's own code.
- The app and the script talk to each other with small messages.

## Project files

| File | What it does |
|---|---|
| `YouTubeTV.csproj` | The project definition: target Windows version, packages and files. |
| `Package.appxmanifest` | The app's identity, name, version, logos and capabilities. |
| `App.xaml` / `App.xaml.cs` | Starts the app, fills the screen, and tells the Xbox the app does not want a mouse pointer. |
| `MainPage.xaml` / `MainPage.xaml.cs` | The web view, the user agent, key and back-button handling, SponsorBlock lookups. |
| `Assets/patcher.js` | All the features: menu, ad blocking, SponsorBlock, controller and keyboard. |
| `Assets/*.png` | The app logos and splash screen. |

## What the script does

**Filters data.** YouTube's page reads its data with the browser's `JSON.parse`. The script wraps that function so every result is cleaned first: ad information is emptied, sponsored feed tiles are removed, and Shorts are removed (depending on your settings).

**Controller input.** The script checks the controller many times a second. It turns D-pad, left stick and **A** into the key presses YouTube TV expects, with repeat when held. **View** opens the menu.

**Keyboard extras.** It adds shortcuts for play/pause, seeking, mute, speed and jumping, and it handles the menu keys.

**The menu.** The ReVanced Menu is drawn by the script on top of the page. It avoids `innerHTML` because YouTube's pages block it.

**SponsorBlock.** The script finds the video ID, asks the app for segments, and skips to the end of any segment the playhead enters.

**Settings.** Choices are saved in the web view's local storage under the key `ytw_settings`.

## What the app does

- Loads `https://www.youtube.com/tv` with a smart-TV user agent (set in `MainPage.xaml.cs`).
- Injects `patcher.js` so it runs on every page load before the page's own code.
- Gives the page keyboard focus once it has loaded.
- Passes **F2** and the **View** button to the script as a backup route to the menu.
- Passes the **B** button (the system back request) to the script as Escape.
- Fetches SponsorBlock segments over the network and hands them back to the script.
- Keeps the Xbox from showing its on-screen pointer.

## Messages between the app and the script

| Direction | Message | Purpose |
|---|---|---|
| Script to app | `sb` with a video ID and categories | "Please fetch SponsorBlock segments." |
| App to script | `sb` with the video ID and the data | "Here are the segments." |
| App to script | calls `__ytMenu()` | Toggle the menu. |
| App to script | calls `__ytBack()` | Send a Back key press. |

## Reliability

- Every feature in the script runs inside a safety wrapper. If one throws an error, the error is logged and the rest keep working. After 25 errors from the same feature it switches itself off and says so.
- The controller loop always schedules its next check before doing any work, so one bad frame cannot stop controller input.
- Cleaning YouTube's data never gets in the page's way: if the cleaning fails, the page receives the original data.
- The **Show recent errors** menu item reads the error log.

## Updates

At startup the app asks GitHub for the newest release of the repository set in `MainPage.xaml.cs` (`UpdateRepo`) and compares its version with the version it is running. Builds are numbered `1.0.<run number>.0`, so a higher release number means a newer build.

## Security notes

- The app only fetches from the SponsorBlock service and loads the YouTube TV page.
- Video IDs are checked against a strict pattern before use, and only known SponsorBlock categories are accepted.
- The signing certificate is made on the build machine for each build and is not kept in the repository.
