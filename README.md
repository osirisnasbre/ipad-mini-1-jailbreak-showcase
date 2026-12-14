[Portfolio](https://github.com/osirisnasbre)  /  [iOS Jailbreaking](https://github.com/users/osirisnasbre/projects/12)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# iPad mini — Jailbreak Customization & Media Tools

On a first-generation iPad mini running iOS 9.3.5, I used an existing jailbreak to customize the interface and build a media workflow with Linux.

## Liquid Glass on a 7.9-inch display

The home screen uses separate artwork for icons, badges and the dock. Custom tweaks extend the visual treatment to SpringBoard, Control Center, the keyboard, the Photos grid and the Music app.

The tweaks target **armv7** and use **Theos** and **MobileSubstrate**. Diagnostic tools help inspect CPU use, screen behavior and gestures on the tablet.

## When artwork alone falls short

Replacing an app icon changes how it looks on the home screen. Once the app opens, iOS draws its own controls. That distinction shaped how I organized the project. The theme bundles hold the icons, dock artwork and notification badges. The compiled tweaks handle views inside system processes and apps, including album navigation in Photos and the offline music interface.

I keep the source alongside the compiled packages and a record of the installed configuration. That makes it possible to compare a change to a tweak with the home-screen layout, package versions and selected preferences from the same device.

## Getting media onto the device

| Destination | Transfer method |
| --- | --- |
| Files and books | A Linux watcher checks for changes every 30 seconds while the tablet is connected over USB. |
| Kodi | Kodi streams videos from a local HTTP server. |
| Music | Import tools prepare tracks, artwork and playlists for an already configured library. |

## A book, a film and an album

For a book, I drop a PDF or EPUB into the watched folder on Linux and connect the iPad. The watcher copies the file over an SSH connection forwarded through the USB cable. Once copied, the book can travel with the tablet.

For a film, the Linux computer serves the video to Kodi over the local network. This saves space on the iPad, with the trade-off that the computer and connection must remain available during playback.

Music takes a third route. Python tools use Mutagen and Pillow to prepare metadata and artwork for batches of tracks. The import workflow relies on an existing library, playlists and device-side helpers. It also uses Clang and the iOS 9.3 SDK to build native tools for the tablet.

## Archive boundaries

The archive covers selected preferences, theme assets, tweaks and transfer tools. It contains neither a jailbreak installer nor a complete device backup.
