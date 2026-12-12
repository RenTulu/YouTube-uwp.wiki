# SponsorBlock

SponsorBlock skips parts of a video that the community has marked, such as sponsor messages, so you do not have to.

## What gets skipped

| Category | What it is | Default |
|---|---|---|
| **Sponsor** | Paid promotion or ads inside the video | On |
| **Self-promo** | Unpaid promotion of the creator's own things | On |
| **Interaction reminder** | "Like and subscribe" style reminders | On |
| **Intro** | The intro of the video | Off |
| **Outro / end cards** | The ending and end cards | Off |
| **Preview / recap** | Previews of what is coming or recaps of what happened | Off |
| **Non-music** | Talking or other non-music sections in music videos | Off |

The first three share one switch: **Skip sponsors, self-promo and reminders**. The others each have their own switch. Turn the main SponsorBlock switch off and nothing is skipped.

## How it behaves

- When the playhead enters a marked segment, the app jumps to the end of it.
- If **Show a "Skipped" message** is on, a short note such as "Skipped: sponsor" appears.
- If you rewind into a segment you skipped, it is skipped again.
- Videos that nobody has submitted segments for play normally. Not every video has segments.

## How the lookup works

1. The app notices which video is playing.
2. It works out a hash of the video ID and sends only the **first four characters** of that hash to the SponsorBlock service (`sponsor.ajay.app`).
3. The service replies with the segments for every video whose hash starts with those characters, and the app keeps the ones for your video.

So the service never receives the full video ID or anything about your account. The Xbox needs an internet connection for this to work.

## Data source

Segment data comes from **SponsorBlock** by Ajay Ramachandran and contributors ([sponsor.ajay.app](https://sponsor.ajay.app)). The SponsorBlock database is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## If it is not skipping

- Check that **Skip sponsors, self-promo and reminders** is on.
- Make sure the Xbox has internet access.
- Remember some videos simply have no submitted segments.
- Turn **Show a "Skipped" message** on so you can see when it works.
