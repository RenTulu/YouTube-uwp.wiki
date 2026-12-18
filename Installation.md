# Installation

This page walks through installing the app on an Xbox from start to finish. You do not need a PC; a phone works.

## What you need

- An Xbox One or Xbox Series X|S with **Developer Mode** turned on
- A phone or computer on the **same network** as the Xbox, with a web browser
- The latest build from the [Releases page](../../releases/latest)

## 1. Turn on Developer Mode

Developer Mode is switched on with Microsoft's **Dev Mode Activation** app on the Xbox. Microsoft requires a Partner Center developer account for this. Follow Microsoft's official instructions for activating Developer Mode on your console. Once it is active, restarting into Dev Mode shows **Dev Home**.

## 2. Open the Device Portal

1. Open **Dev Home** on the Xbox. It shows the console's address (an IP address).
2. In a browser on your phone or PC, open the Device Portal for that address. It is a secure page on port `11443`, written like `https://<your-xbox-ip>:11443`.
3. Your browser may warn that the connection is not private. That is normal for the console's own certificate. Continue to the page.
4. The first time, you will be asked to set up a user name and password for the portal.

## 3. Download and unzip the build

1. On the [Releases page](../../releases/latest), download **`YouTubeReVanced-Xbox.zip`**.
2. Unzip it. Inside you will find a build folder containing:
   - the main package, a file ending in **`.msix`**
   - a **`Dependencies`** folder with an **`x64`** folder inside it holding several **`.appx`** files

## 4. Install the app

1. In the Device Portal, open the **Add** (install app) section.
2. Choose the **`.msix`** file as the main package.
3. Add **every `.appx` file** from `Dependencies\x64` as dependencies. Do not skip any. The names can vary slightly between builds, but expect packages such as the Visual C++ libraries, `Microsoft.UI.Xaml` and the .NET runtime.
4. Start the install and wait until it says it has finished.
5. Go back to the Xbox and find **YouTube ReVanced** in your apps list.

> **Tip:** if the install ends with `0x80070005` (access denied), the old copy is probably still installed. See [Updating](#updating) below.

## 5. First launch and sign-in

1. Open **YouTube ReVanced**.
2. The first time, YouTube TV offers to sign in. Choose the option to sign in with a code or a QR code.
3. On your phone, open the YouTube activation page, enter the code (or scan the QR code), and approve the sign-in.
4. Press **View** on the controller (or **F2** on a keyboard) to open the [ReVanced Menu](ReVanced-Menu).

## Updating

The app checks your GitHub releases a few seconds after it starts and shows a message like "Update available: v1.0.20 (you have 1.0.12)" when a newer version exists. You can also check any time from the ReVanced Menu with **Check for updates now**. The check only works if the repository's releases are public.

You install the new version yourself. Each release has a higher version number than the one before it, so the Xbox normally treats a new release as an update.

If the install is refused:

1. **Uninstall the old app** first (see below).
2. Install the new release again, starting with the dependencies and then the `.msix`.

Uninstalling also clears the app's saved settings, so you will need to set your options again.

## Uninstalling

- **On the Xbox:** highlight the app on the home screen, press **Menu**, then choose **Manage** or **Uninstall**.
- **In the Device Portal:** open the list of installed apps, find **YouTube ReVanced**, and uninstall it.

## Where files should be installed

If the install fails with an access error, make sure new apps are going to the **internal drive**. Some Xbox setups block sideloaded installs to an external drive.
