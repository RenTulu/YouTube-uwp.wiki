# FAQ

## General

### What is this app?
An unofficial Xbox Dev Mode app that opens the YouTube TV page and adds ad blocking, SponsorBlock, Shorts hiding, playback tools and a settings menu.

### Why is it called "ReVanced"?
ReVanced is a well-known project that adds features to YouTube on Android. This app borrows the idea (ad blocking, SponsorBlock and extra options) but is a separate project with its own code, built for Xbox. It is not affiliated with ReVanced.

### Is it official?
No. It is an unofficial fan project and is not affiliated with YouTube or Google.

### Is blocking ads allowed?
Blocking ads can go against YouTube's Terms of Service, and it can stop working at any time. The reliable, allowed way to watch without ads is **YouTube Premium**: sign in with a Premium account in the app.

### Can I get it on the Microsoft Store?
No. It runs only through Xbox Developer Mode on your own console.

## Using the app

### Does the mouse work?
No. In testing, the Xbox did not pass mouse input to this kind of app, so the app is built for a **controller** and a **keyboard**. The app also tells the Xbox it never needs an on-screen pointer, so none should appear.

### Does a keyboard work?
Yes. Arrow keys, Enter and Esc move around, and there are shortcuts for play/pause, seeking, mute, speed and jumping. See [Controls](Controls).

### How do I open the settings?
Press **View** on the controller, or **F2** (or the backtick key) on a keyboard.

### How do I save a favorite YouTuber?
Play one of their videos, open the [Favorites](Favorites) menu with **F3** or by clicking the right stick, and press **A** or **Enter** on the *Add* row.

### How do I save a video for later?
Play it, open the [Watch Later](Watch-Later) menu with **F10**, and press **A** or **Enter** on the *Add* row. Your place in the video is saved too.

### How will I know there is a new version?
A few seconds after the app starts it checks your GitHub releases and shows a message if a newer one exists. You can also use **Check for updates now** in the ReVanced Menu. You install the new version yourself.

### Do I need a PC?
No. The app can be installed from a phone through the Device Portal, and it can be built entirely on GitHub from a phone.

### Which Xbox models work?
Any Xbox One or Xbox Series X|S that has Developer Mode enabled.

### Do I need to sign in?
You can use YouTube without signing in, but signing in gives you your subscriptions and history. The app uses the YouTube TV sign-in with a code or QR code.

### Does it work offline?
No. It needs an internet connection, as YouTube does.

## Settings and data

### Where are my settings stored?
On your console, with the app. They stay between launches. Uninstalling the app removes them.

### Does the app collect my data?
The app has no analytics or tracking of its own. Everything else is normal traffic between the app and YouTube, as when using YouTube TV in a browser. For SponsorBlock, only the first four characters of a hash of the video ID are sent to the SponsorBlock service. See [SponsorBlock](SponsorBlock).

## Technical

### Why is it a Debug build?
A Debug build matches the framework packages usually already present on a console in Developer Mode, which avoids launch errors such as `0x80070002`. It is meant for personal use on your own console.

### Why do I need to install so many dependency files?
The app relies on shared Windows components (the Visual C++ libraries, the XAML library and the .NET runtime). The console needs them installed so the app can run.

### Can I change the app name or version?
Yes. See [Building From Source](Building-From-Source#changing-the-name-and-version).

### Can I add my own features?
Yes. See the [Developer Guide](Developer-Guide) and the [Roadmap](Roadmap).
