# Developer Guide

How to add features to the app. Most features live in one file: `YouTubeTV/Assets/patcher.js`.

## How settings are defined

Settings have three parts near the top of `patcher.js`:

1. **`DEFAULTS`**: every setting and its starting value.
2. **`ITEMS`**: the rows shown in the ReVanced Menu.
3. **Your feature code**: reads the setting with `S.settingName`.

The current settings object is called `S`, and it is saved automatically when you change something in the menu.

## Add a new on/off setting

1. Add it to `DEFAULTS`:

```js
const DEFAULTS = {
  // ...existing settings...
  myFeature: false,
};
```

2. Add a row to `ITEMS` (put it under the section you want):

```js
['myFeature', 'Do my new thing'],
```

3. Use it in your code:

```js
if (S.myFeature) {
  // do the thing
}
```

## Add a setting with several choices

Give the row a list of options as the third item. Pressing select cycles through them:

```js
['myMode', 'Mode', ['Low', 'Medium', 'High']],
```

and add `myMode: 'Low'` to `DEFAULTS`.

## Add a section heading

A row whose name starts with `#` is a heading:

```js
['#My section'],
```

Headings are skipped when moving through the menu.

## Add a keyboard shortcut

Shortcuts live in the `switch (e.key)` block in the **keyboard extras** section. Add a new case:

```js
case 'n':
  if (v) { v.currentTime = 0; toast('Back to the start', 900); }
  break;
```

`v` is the current video. `toast('text', milliseconds)` shows a short message.

## Menu keys and buttons

The keys and buttons that open the menus come from four settings: `menuKey`, `favKey`, `menuPad` and `favPad`. To add another choice, add it to that row's list in `ITEMS`. Controller buttons also need an entry in `PAD_BUTTONS` (name to button number).

## Add a controller button

Controller code is in the `poll` function. Standard button numbers: 0 A, 1 B, 2 X, 3 Y, 4 LB, 5 RB, 6 LT, 7 RT, 8 View, 9 Menu, 12 to 15 the D-pad. Look at how the LB and RB seek code remembers the previous state so a button press only fires once.

## Change the user agent

Open `YouTubeTV/MainPage.xaml.cs` and edit the `UserAgent` constant. This is the first thing to try if YouTube shows "Something went wrong" right after loading.

## Change the start page

In the same file, edit `StartUrl`.

## Add a SponsorBlock category

1. In `MainPage.xaml.cs`, add the category name to the `SbCategories` list.
2. In `patcher.js`, add a setting and push the category name inside `sbCats()`.

## Keep features from breaking each other

Wrap new timers and handlers with the helpers near the top of `patcher.js`:

```js
every('my-feature', 1000, () => { /* runs every second */ });
window.addEventListener('keydown', guard('my-keys', (e) => { /* ... */ }), true);
```

`guard` catches errors, logs them for **Show recent errors**, and switches the feature off after repeated failures. `every` is a guarded `setInterval`.

## Things to keep in mind

- **Do not use `innerHTML`.** YouTube's pages block it. Build elements with `createElement` and `textContent` instead.
- **Do not assume the page is ready.** The script runs before the page exists, so wait for `document.body` before adding elements.
- **Keep settings saved.** Anything that should survive a restart needs a key in `DEFAULTS`.
- **The script runs in the main page only.** It exits if it is loaded inside a frame.
- **Test the syntax.** If you have Node.js, `node --check Assets/patcher.js` catches typing mistakes before you build.

## Changing app details

The app name, logo files and version are in `Package.appxmanifest`. The repository checked for updates is the `UpdateRepo` constant in `MainPage.xaml.cs`. The workflow already renames the app and sets the version, so you usually do not need to edit them by hand. See [Building From Source](Building-From-Source).
