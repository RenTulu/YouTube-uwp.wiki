# Roadmap

A running list of what is done, planned and imagined. Tick a box with `[x]` when something ships, and add lines whenever you think of something new.

## Done

- [x] Controller and keyboard navigation
- [x] Ad blocking, plus a backup ad skipper
- [x] SponsorBlock with a switch for each category
- [x] Hide Shorts
- [x] ReVanced Menu with saved settings
- [x] Default playback speed, loop, seek step and sleep timer
- [x] Keyboard shortcuts (play/pause, seek, mute, speed, jump)
- [x] A GitHub Release on every build
- [x] Favorites menu, first version (add, remove and list favorite channels with **F3**)
- [x] Controller shortcut for Favorites (click the right stick)
- [x] Choose your own keys and controller buttons for opening each menu
- [x] Watch Later list that remembers where you were in each video
- [x] Per-channel playback speed (in Favorites)
- [x] Menu colors and size, an on-screen clock and a progress bar
- [x] Sleep timer option for the end of the video
- [x] Search fix: shortcuts no longer interfere with typing
- [x] Update notice (checks your GitHub releases)
- [x] Support server QR code in the README and the menu
- [x] Menu scrolling fix, with page jumps for long lists
- [x] Sturdier code: features are isolated so one failure cannot stop the rest
- [x] On-screen pointer turned off for good (pointer mode set to WhenRequested)

## Planned

- [ ] **Favorites: reliable jump to a channel.** The menu and saving work, but the address style for opening a channel page is still experimental (routes A, B and C). Confirm the real one with *Show the current address*.
- [ ] Favorites: reorder, rename and save more than channels (videos, playlists)

### Favorites: what is built and what is next

Built in the first version:

- A second menu, styled like the ReVanced Menu, opened with **F3** or a click of the right stick.
- A saved list of channels, stored separately from the other settings.
- Adding the channel of the video you are watching, and removing channels.

Still to do: confirm how the TV interface addresses a channel page so that opening a favorite always works. See [Favorites](Favorites).

## Ideas

- [ ] Per-channel SponsorBlock on or off
- [ ] Hide channels or keywords from the feed
- [ ] Video quality picker
- [ ] Export and import settings and favorites
- [ ] Custom menu colors beyond the four presets
- [ ] Confirm and harden the "Are you still watching?" dismiss option on a real console

## Add your own

Copy this line, paste it under *Planned* or *Ideas*, and fill it in:

```md
- [ ] **Feature name**: what it does, and how you would open or use it
```

To build a feature, see the [Developer Guide](Developer-Guide).
