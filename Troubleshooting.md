# Troubleshooting

Find your problem below. Errors are grouped into installing, launching, using the app, and building.

## Installing

| Problem | Cause | Fix |
|---|---|---|
| **`0x80070005` "Access is denied"** when adding the app | The old copy is still installed, or the console is blocking installs to the chosen drive. | Uninstall the old app, then install again. Make sure apps install to the **internal drive**. |
| Install is refused as an update | A new build is signed with a fresh certificate, so the console may treat it as a different app. | Uninstall the old app first. |
| **Dependencies** are missing or unclear | The app needs several framework packages. | Add **every** `.appx` file from `Dependencies\x64` together with the `.msix`. |
| The Device Portal page will not open | The console, phone and network are not lining up. | Check that the console is in Developer Mode, is on the same network, and that you used `https://` and port `11443`. Accept the certificate warning. |

## Launching

| Problem | Cause | Fix |
|---|---|---|
| **`0x80070002`** or "Please try again, that didn't work" when opening the app | A required dependency package is not installed. | Install every `.appx` in `Dependencies\x64`, then the `.msix`. Use the Debug build from the releases page. |
| App opens and closes straight away | Usually a missing dependency or a failed WebView start. | Reinstall with all dependencies. If a message appears in the top-left corner, note it. |
| A message in the top-left saying **"Failed to start WebView2"** | The console could not start the web component. | Restart the console and try again. Reinstall if it continues. |
| A message saying **"Load failed"** | The page could not load. | Check the Xbox's internet connection, then restart the app. |

## Using the app

| Problem | Cause | Fix |
|---|---|---|
| Black screen with YouTube's **"Something went wrong"** and a QR code | The page loaded but the player failed. | Open the menu with **View** or **F2** and turn **Block ads** off, then retry. Scanning the QR code on your phone shows the exact error code. |
| A video will not play | Ad blocking interfering with this video. | Turn **Block ads** off, then **Backup ad skipper** off, one at a time. |
| The menu does not open | The page has not finished loading, or the button was missed. | Wait for YouTube to finish loading and try **View**, **F2** and the backtick key. |
| The menu opens as an empty black bar | A bug in an older build. | Update to the latest release. |
| The menu opens but is cut off, or **scrolling gets stuck** | An older build lost its scroll position and could be cut off at a larger menu size. | Update to the latest release. The menu now keeps its place, always keeps the highlighted row on screen, and has page jumps (**LB / RB**, **Page Up / Page Down**, **Home / End**). |
| Ads still appear | Ad blocking is best effort. | Make sure **Block ads** and **Backup ad skipper** are on, restart the app, or use YouTube Premium. See [Ad Blocking](Ad-Blocking). |
| No sound after an ad | An old build did not restore volume. | Update to the latest release. |
| SponsorBlock never skips | The video may have no segments, or there is no internet. | Check the main SponsorBlock switch, turn on the "Skipped" message, and confirm the console is online. See [SponsorBlock](SponsorBlock). |
| Shorts still show | Hide Shorts is best effort. | Go back to the home screen after switching it on, or restart the app. |
| My settings disappeared | The app was uninstalled or reinstalled. | Settings are stored with the app. Set them again, or note them before updating. |
| Opening a favorite does nothing or shows the wrong page | The channel address style is still experimental. | In the ReVanced Menu change **Channel route** to B or C and try again. See [Favorites](Favorites#if-opening-a-favorite-does-not-work). |
| A favorite shows as **Unnamed channel** | The channel's name was not in the video's data. | Browse a bit (the home feed or the channel's videos) and reopen Favorites; the name fills in automatically. |
| "Play a video first" when adding a favorite | The app has not seen a channel yet. | Start any video, then open the Favorites menu and add it. |
| A **pointer or cursor shows on screen** | An older build let the Xbox show its own mouse pointer over the page. | Update to the latest release. The app now tells the Xbox it never needs a pointer. |
| A feature stopped working and a message said it was **turned off after repeated errors** | One feature in the app's script kept failing, so it switched itself off to protect everything else. | Restart the app. Use **Show recent errors** in the ReVanced Menu to see the last error. |
| No update message appears | The repository's releases are private, or the console has no internet. | Make the repository public, or check for updates manually with **Check for updates now**. |
| The mouse or a cursor does nothing | The mouse is not supported. | See the [FAQ](FAQ#does-the-mouse-work). |
| **Letters, spaces or Backspace do the wrong thing when typing in search** | An older build treated typing as shortcuts. | Update to the latest release. Shortcuts now stay out of the way whenever a text box has focus or you are on the search screen. You can also set **Keyboard shortcuts** to *Off*. |
| Keyboard shortcuts do nothing | By default they only work while a video is open, you may be typing in a text box, or the page does not have focus. | Click away from the search box and press the key again. The app gives the page focus after it loads. |

## Building on GitHub

| Problem | Cause | Fix |
|---|---|---|
| The workflow run is **red** | A step failed. | Open the run, tap the step with the red mark, and read the last 15 to 20 lines. |
| A **workflow file** or YAML error straight away | Indentation went wrong when pasting, or part of the file was lost. | Re-paste the whole `build.yml`. Check the line count against the original. |
| The run finishes in seconds with **no artifact** | The pasted workflow was cut short, so the build steps are missing. | Replace the whole file and run again. A real build takes several minutes. |
| The **Artifacts** box is empty | The run is still going, failed, or you are on the phone layout. | Wait for a green tick, then open the run summary and scroll to the bottom. Switch your browser to **Desktop site** if it is hidden. |
| No **release** was created | The workflow has no permission to write. | In the repo go to **Settings > Actions > General > Workflow permissions**, choose **Read and write permissions**, save, and run again. |
| `src.zip` not found | The project zip is not in the repo root. | Upload `src.zip` to the root of the repository. |

## Still stuck?

Note exactly what you see (the message, the error code, and what you were doing), and check the [FAQ](FAQ).
