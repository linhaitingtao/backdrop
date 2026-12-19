# Backdrop

> **Fork notice:** This project is a fork of
> [Irozuku/backdrop](https://github.com/Irozuku/backdrop). The original project
> provides the core Backdrop plugin, themes and panel.

Backdrop puts an image of your choice behind Orca's terminals and agent chats. The image sits under
a tint made from the active theme's background color, so it follows light and dark mode and text
stays readable.

This fork keeps Backdrop's panel background transparent and is designed to blend into the glass
layout provided by [orca-css-patch](https://github.com/linhaitingtao/orca-css-patch) on Windows.

## Screenshots

The screenshots use the same chosen illustration to show the theme tint and the optional glass
layout while keeping the wallpaper visible.

| Backdrop Dark | Backdrop Light |
| --- | --- |
| ![Orca in its dark theme with a chosen illustration behind the terminal and the Backdrop panel open on the right](media/screenshot-dark.png) | ![Orca in its light theme with the same illustration under a pale tint and the Backdrop panel open on the right](media/screenshot-light.png) |
| **Backdrop Dark:** the image under the dark palette, with its preview and controls in the Backdrop panel. | **Backdrop Light:** the same image and panel with a pale tint that follows the light theme. |

![Backdrop and orca-css-patch on Windows, with the wallpaper visible through the top bar, app rail, sidebars, terminal and project explorer](media/screenshot-orca-css-patch.png)

*Backdrop with orca-css-patch on Windows: the optional patch extends the wallpaper through Orca's
surrounding glass surfaces. Backdrop also works on its own.*

## What it does

- Adds two app themes, **Backdrop Dark** and **Backdrop Light**, that look like Orca's built-in
  themes plus a background image.
- Adds a **Backdrop** panel (layers icon in the right sidebar) where you pick an image, preview it
  and adjust it.
- Lets you set opacity, blur, fit (cover, contain or tile) and position, and turn the image on or
  off. Everything is saved and survives restarts.
- Ships with a built-in abstract image, used until you pick your own.
- Uses a transparent panel background in this fork so the wallpaper and glass surfaces remain
  visible behind the controls.
- Works offline: no network requests, no telemetry, no tracking. Your image never leaves your
  computer.

## Use with orca-css-patch

[orca-css-patch](https://github.com/linhaitingtao/orca-css-patch) is an optional companion project
for Windows. It is not another Orca plugin: it injects user CSS into Orca's desktop renderer.

The two projects have separate jobs:

| Project             | Responsibility                                                                                                                  |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Backdrop            | Prepares the image, writes the theme background and saves your appearance settings.                                             |
| orca-css-patch      | Makes Orca's app rail, sidebars, top bars and plugin-panel host translucent with blurred glass so the Backdrop wallpaper shows through. |

Neither project requires the other. Backdrop works on its own, but Orca limits a theme background
to terminals and agent chats. With orca-css-patch, the same wallpaper also appears through Orca's
surrounding glass surfaces while controls stay readable. The patch's current styles activate only
while a Backdrop theme is active and **Reduce visual effects** is off.

### Set up both

1. Install and configure Backdrop as described below, then select **Backdrop Dark** and/or
   **Backdrop Light** in **Settings → Appearance**.
2. On Windows, follow the [orca-css-patch README](https://github.com/linhaitingtao/orca-css-patch)
   to apply the patch and keep its `custom.css` synchronized.
3. Keep **Reduce visual effects** off in Orca.
4. Press **Ctrl+Shift+R** after changing the image or blur, or when the two projects need Orca to
   repaint.

orca-css-patch is an unofficial patch that modifies Orca's `app.asar`. An Orca update can overwrite
that patch, so it may need to be reapplied according to that project's instructions. Backdrop
continues to work without it.

## Set it up

1. Load Backdrop from a folder (see [Install](#install)) and approve it.
2. In **Settings → Appearance**, choose **Backdrop Dark** as your dark theme and **Backdrop Light**
   as your light theme.
3. In **Settings → Terminal**, set **Background opacity** below 100%. Around 70 to 85% shows the
   image and keeps terminal text crisp.
4. Open the **Backdrop** panel and press **Choose image**, or drop an image file on the panel.
5. Press **Ctrl+Shift+R** (Force Reload, **Cmd+Shift+R** on macOS) once so Orca repaints with the
   new image. Do the same after you change the blur level or reset.

The panel reads PNG, JPEG, WebP, GIF, BMP and AVIF files. It resizes the image to at most 2560
pixels on its long side, prepares one copy for each blur level and saves them as WebP files of at
most 2 MB, the limit Orca sets for theme backgrounds.

## Commands

| Command                              | What it does                                                                          |
| ------------------------------------ | ------------------------------------------------------------------------------------- |
| `Backdrop: Choose Image`             | Opens the Backdrop panel, where **Choose image** opens your system's file picker.     |
| `Backdrop: Toggle Background Image`  | Turns the image on or off. The **Backdrop** item in the status bar does the same.     |
| `Backdrop: Reset`                    | Forgets your image and puts every setting back to its default.                        |

## Settings

Change these in the Backdrop panel or on Backdrop's page in Orca's **Settings → Plugins**.

In the panel, the preview follows the controls as you change them, and nothing is saved until you
press **Apply** (or **Revert** to drop the changes). Apply saves everything at once, because each
save makes Orca reload the plugin's folder, panel included. Changes made in Orca's Settings are
grouped and saved a moment later. Opacity, fit, position and the on and off switch reach the
window as soon as they are saved; a new blur level needs a Force Reload, like a new image.

| Setting                   | Values                                       | Default |
| ------------------------- | -------------------------------------------- | ------- |
| Show the background image | on or off                                    | on      |
| Image opacity             | 0.05 to 1: how much the image shows through the tint | 0.5     |
| Blur                      | None, Soft, Medium, Strong, Heavy            | None    |
| Fit                       | Cover, Contain, Tile                         | Cover   |
| Position                  | Center, Top, Bottom, Left, Right             | Center  |
| Dark colors from          | Orca default, or any installed dark theme    | Orca default |
| Light colors from         | Orca default, or any installed light theme   | Orca default |

## Use another theme's colors

Orca only shows a background image as part of a theme, and a plugin cannot add an image to
someone else's theme. Instead, Backdrop can borrow one: in the panel's **Colors** section, pick
any installed dark theme for Backdrop Dark and any installed light theme for Backdrop Light, then
press **Apply**. Backdrop copies that theme's colors and code highlighting, and your image is
tinted with its background color. You still select Backdrop Dark and Backdrop Light as your
themes.

Orca has no official way for one plugin to read another plugin's themes, so Backdrop reads them
from Orca's installed plugins folder. If a future Orca stores them differently, or you uninstall the
theme you picked, Backdrop falls back to Orca's default colors and the panel says so. A theme
whose code highlighting would push the file past Orca's 16 KiB limit keeps its colors but not its
highlighting.

## Install

Backdrop needs to rewrite its own theme files to show your image, and Orca only allows that for a
plugin loaded from a folder on your computer:

```sh
git clone https://github.com/linhaitingtao/backdrop.git
orca plugin dev load ./backdrop
```

Or in Orca: **Settings → Plugins → Turn on plugins → Development folders…** and add the folder.
Orca asks you to approve it: Backdrop runs a small worker and stores its settings and your image
metadata in its own storage.

A copy installed from a catalog or a Git URL is read-only, because Orca checks installed plugins
against their content hash. That copy shows the built-in image with the default settings, and the
panel explains how to switch to a folder.

## How it works and its limits

Orca plugins cannot inject CSS or draw over the whole window. The one supported way to paint an
image behind the interface is an app theme's `background`, so Backdrop is built on that:

- The worker writes `themes/backdrop-dark.json` and `themes/backdrop-light.json` from your
  settings, and points their background at your image in `.orca/backdrop/`. Orca reloads a
  development folder's themes when they change.
- Orca paints the image on the window body and veils it with the theme's `--background` color.
  The opacity setting is that veil, which is why the tint follows light and dark mode.
- **Backdrop alone shows the image only through terminals and agent chats**, and only while the
  terminal **Background opacity** is below 100%. Sidebars, editors, tab bars and settings pages
  stay opaque. This is Orca's own rule for theme backgrounds and keeps them readable. On Windows,
  the optional orca-css-patch pairing adds translucent glass around the app rail, sidebars, top
  bars and Backdrop panel.
- **Orca never blurs theme backgrounds**, so Backdrop bakes the blur into the image when you
  pick it: the five blur levels are five prepared files.
- **A new image needs a window reload.** Orca serves a theme's image at a fixed address, and the
  window keeps the picture it already loaded. After you choose an image, change the blur level or
  reset, press **Ctrl+Shift+R** (Force Reload) once. Backdrop cannot reload the window itself.
- **System transparency must be on.** When the OS asks for reduced transparency (Windows
  **Transparency effects** off, or macOS **Reduce transparency** on), Orca drops every theme
  background, even with its own **Reduce visual effects** setting off. The panel says so when it
  happens.
- **You need the Backdrop themes selected.** A plugin cannot add an image to another theme, and
  Orca refuses background images in themes a plugin publishes at runtime.
- **Running from a Git clone**, changing settings edits the two theme files in your working tree.
  `Backdrop: Reset` puts them back to the committed version.
- Animated images and videos are not used; Orca's background video support needs a file shipped
  with the plugin.

## Development

```sh
orca plugin types .
orca plugin test .
orca plugin validate .
```

`src/worker.ts` is the worker, `src/backdrop.ts` holds the theme and settings logic, and `panel/`
is the panel. Orca transpiles the TypeScript when it loads it; there is no build step.

## License

[MIT](LICENSE)
