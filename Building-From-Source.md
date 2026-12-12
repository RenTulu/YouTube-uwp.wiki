# Building From Source

You can build the app yourself with GitHub Actions, entirely from a phone. Nothing needs to be installed locally.

## How the build works

The workflow (`.github/workflows/build.yml`):

1. unpacks the project from `src.zip`
2. sets the app name (**YouTube ReVanced**) and the version (`1.0.<run number>.0`)
3. creates a temporary signing certificate
4. restores packages and builds a **Debug x64** package that can be sideloaded
5. uploads the build as a workflow artifact
6. zips the build and publishes a **GitHub Release** with the zip and the certificate

## Set it up

1. **Create a repository** on GitHub.
2. **Upload `src.zip`** to the root of the repository (Add file, then Upload files). Leave it zipped; the workflow unpacks it.
3. **Create the workflow:** choose Add file, then Create new file. Type `.github/workflows/build.yml` as the name (typing the slashes makes the folders), paste in the workflow, and commit.
4. **Allow releases:** go to **Settings > Actions > General > Workflow permissions**, choose **Read and write permissions**, and save.
5. **Run it:** open the **Actions** tab, choose **Build YouTube TV (Xbox)**, and tap **Run workflow**.
6. **Wait** a few minutes. A green tick means success.
7. **Download** the build from the new entry on the repo's **Releases** page, or from the **Artifacts** section at the bottom of the run page.

If you paste the workflow and some of it is lost, paste it again in two parts and check the line count.

## Changing the name and version

Both are set by steps in `build.yml`:

- **Rename app** replaces `YouTube TV Wrapper` with the name you want.
- **Set version** replaces `1.0.0.0` with `1.0.<run number>.0`, so the version rises on every build.

Edit the text inside those steps and commit. Avoid the characters `&`, `<` and `>` in the name.

## Changing the code

There are two ways to change the app's code.

**Option A: replace `src.zip`.** Create a new zip of the project folder and upload it to the repo root in place of the old one. This is the simplest way if you are given an updated project zip.

**Option B: commit the project folder directly.** Upload the `YouTubeTV` folder as normal files instead of a zip, then delete the **Unpack project** step from `build.yml`. Now you can edit each file, such as `YouTubeTV/Assets/patcher.js`, right in the GitHub web editor on your phone.

## Docs-only changes

To avoid rebuilding when you only change documentation, the workflow ignores pushes that only touch Markdown files, images, `wiki.zip` or the wiki workflow.

## Project layout

See [How It Works](How-It-Works#project-files) for what each file does.

## Build notes

- The runner is `windows-2022`, because the app needs the Windows 10 SDK (19041).
- The signing certificate is created fresh on every run (`CN=YouTubeXbox`), so each build is signed with a different certificate. That is why you may need to uninstall the old app before installing a new one.
- The package is built as **Debug x64** on purpose. See the [FAQ](FAQ#why-is-it-a-debug-build).
