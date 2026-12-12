# Ad Blocking

Ad blocking works in layers. Each one can be switched in the [ReVanced Menu](ReVanced-Menu).

## Layer 1: remove ad data (Block ads)

YouTube sends the TV app its video details and feed contents as data. The app's script looks at that data before the page uses it and removes:

- **Video ad information**, so the player is never told to play ads before or during a video
- **Sponsored tiles** in the feed (promoted video and ad slots)

Because the ads are removed at the source, there is nothing to play, skip or wait for.

## Layer 2: backup ad skipper

If an ad still starts playing, the backup skipper reacts. About four times a second it checks whether an ad is showing. If so, it:

1. mutes the video
2. plays the ad at 16x speed
3. clicks any Skip button it finds

When the ad ends, it restores your sound and normal speed.

You can turn this off separately with **Backup ad skipper**.

## What it does not do

- It cannot remove ads that YouTube builds directly into the video stream itself.
- It is **best effort**. YouTube changes its pages often, so parts of ad blocking can stop working without warning. The app's code was written without being able to test every layout on a console.
- Changes apply to content loaded after you change a setting.

## If something goes wrong

- **A video will not play:** turn **Block ads** off, try again, then turn **Backup ad skipper** off if needed. See [Troubleshooting](Troubleshooting).
- **Ads still appear:** try again after restarting the app, make sure both ad switches are on, and see below.

## The reliable option

Blocking ads may go against YouTube's Terms of Service, and it can break at any time. The reliable, allowed way to watch without ads is **YouTube Premium**: sign in with a Premium account in the app and ads do not appear at all.
