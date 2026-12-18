# Favorites

The Favorites menu is a shortcut list of your favorite YouTubers. Add a channel while you watch it, then jump back to it from anywhere in the app.

> **First version.** Adding and removing favorites is solid. Jumping to a channel page is **experimental**, because the exact address the YouTube TV page uses for channels still needs to be confirmed on a real console. See [If opening a favorite does not work](#if-opening-a-favorite-does-not-work).

## Open the Favorites menu

| Input | Action |
|---|---|
| Controller | Click the **right stick** (R3) by default |
| Keyboard | **F3** by default |
| ReVanced Menu | **Open the Favorites menu** (under *Favorites*) |

Press the same button or key again to close it. You can change these in the ReVanced Menu under **Keys and buttons**. See [Controls](Controls#choosing-your-own-keys-and-buttons).

## Add a favorite

1. **Play a video** from the channel you want. The app reads the channel from the video's data, so a video has to have started.
2. Open the Favorites menu.
3. The first row says **Add: Channel name**. Press **A** or **Enter** on it.

A message confirms it was added. If the channel is already saved, you get a message saying so.

### Channel names

The app reads the channel's name from the video's data. If the name is not there, the channel is saved as **Unnamed channel** followed by a few letters of its ID. As you browse, the app looks for the channel's name in other pages YouTube loads (for example a video's channel link or the home feed) and fills it in on its own, so the name usually appears after a little browsing and reopening the menu.

## Open a favorite

Highlight a channel in the list and press **A** or **Enter**. The app tries to jump to that channel's page.

## Set a playback speed for a channel

Highlight a channel and press **Left** or **Right** (on the controller or keyboard) to choose a speed for that channel only: Default, 0.75x, 1x, 1.25x, 1.5x, 1.75x or 2x. The chosen speed shows on the right of the row and is used whenever you play one of that channel's videos. **Default** uses your normal [default playback speed](Playback-Features#default-playback-speed).

## Remove a favorite

Highlight a channel and press **X** on the controller, or **Delete** (or **X**) on the keyboard.

## Controls in the Favorites menu

| Action | Controller | Keyboard |
|---|---|---|
| Move up / down | D-pad or left stick | Arrow keys |
| Channel speed | Left / Right | Left / Right |
| Open or add | **A** | **Enter** or **Space** |
| Remove | **X** | **Delete** or **X** |
| Close | **B** or right stick click | **Esc**, **Backspace** or **F3** |

## Where favorites are stored

Favorites are saved on your console with the app, separately from the other settings. **Reset all settings to defaults** does not delete them. Uninstalling the app removes them.

## If opening a favorite does not work

YouTube's TV page is controlled by an address after a `#` sign. The address for a watch page is known (`#/watch?v=...`), but the address for a channel page has not been confirmed. The app therefore has three experimental routes to try.

**To try the routes:**

1. Open the ReVanced Menu.
2. Under *Favorites*, change **Channel route** to **B**, then **C** (it starts on **A**).
3. Open the favorite again after each change.

**To help find the right one:**

1. Go to a channel page in the app by hand (for example through search or a video's channel link).
2. Open the ReVanced Menu and choose **Show the current address**.
3. The address appears on screen for a few seconds. That tells us exactly how channel pages are addressed, so a later version can use it for every favorite.

## Limits of the first version

- Only **channels** can be saved, not videos or playlists.
- A channel can only be added after you have played one of its videos.
- Favorites are not shared between consoles.
- The list has no reordering yet.
