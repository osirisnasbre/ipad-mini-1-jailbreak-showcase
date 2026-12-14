[Portfolio](https://github.com/osirisnasbre)  /  [iOS Jailbreaking](https://github.com/users/osirisnasbre/projects/12)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# iPad mini — Jailbreak Customization & Media Tools

I wanted to take a book away from my desk, watch a film stored on my Linux computer and browse an album with its cover in the iPad's built-in Music app. Each activity puts a different demand on a first-generation iPad mini. A book should still open after I unplug the cable. A film can stay on the computer. A song needs to appear in the right library, with the artwork and playlist information that make it easy to find.

I used an existing jailbreak on iOS 9.3.5 to customize the interface and build tools around those three routines. The project brings together a Liquid Glass theme, compiled tweaks for the tablet's 32-bit processor and a set of Linux utilities. The original jailbreak is a prerequisite for the customized setup. My contribution starts with the changes made on top of it.

<table>
<tr>
<td width="33%" valign="top"><strong>Environment</strong><br>iPad mini 1</td>
<td width="33%" valign="top"><strong>Focus</strong><br>iOS customization</td>
<td width="33%" valign="top"><strong>Highlight</strong><br>USB media transfer</td>
</tr>
</table>

<details>
<summary><strong>Contents</strong></summary>

1. [Languages and tools](#languages-and-tools)
1. [Designing for a 7.9-inch screen](#designing-for-a-79-inch-screen)
1. [Inside Photos, Music and the system controls](#inside-photos-music-and-the-system-controls)
1. [How Photos handles a changing library](#how-photos-handles-a-changing-library)
1. [Moving from thumbnails to the viewer](#moving-from-thumbnails-to-the-viewer)
1. [Three routes from Linux to the tablet](#three-routes-from-linux-to-the-tablet)
1. [What happens when the cable comes back](#what-happens-when-the-cable-comes-back)
1. [Recording a visual problem](#recording-a-visual-problem)
1. [Keeping a record of the setup](#keeping-a-record-of-the-setup)

</details>

## Languages and tools

| Area | Technology | Role in this project |
| --- | --- | --- |
| Interface | Objective-C, UIKit and Photos | The album grid and photo viewer use native views and the system photo library. |
| Runtime customization | C, Objective-C runtime and MobileSubstrate | The tweaks adjust layout and appearance inside the affected apps. |
| Build and signing | Shell, Clang and ldid | The build scripts compile the tweaks for ARMv7 and sign the resulting libraries. |
| Linux media tools | Python and Apple File Conduit (AFC) | The transfer utility checks the destination on the tablet before copying files over USB. |

## Designing for a 7.9-inch screen

An app icon, a notification badge and the dock occupy very different amounts of space on the home screen. A highlight that gives the dock a visible edge can take up most of a small badge. I kept separate artwork for these elements so that each could be adjusted at the size where it appears. The home screen and lock screen also have their own backgrounds.

SpringBoard, the part of iOS that manages the home screen, is only the beginning of the interaction. Tap Photos and the tablet moves into an album grid. Open a picture and the grid gives way to a viewer. Bring up the keyboard or adjust the volume and another layer appears over the app. The theme needs to account for those transitions as well as the icons that launch each app.

I separated the work into two kinds of changes. Theme bundles carry resources such as icons, badges and dock artwork. Compiled tweaks handle interface behavior and appearance within system processes and individual apps. That split lets me revisit the artwork for an icon independently of the code responsible for the view behind it.

## Inside Photos, Music and the system controls

The Photos work spans the album list, the grid inside an album and the screen used to view a single image. The source separates album data and actions from the controllers that display the grid and viewer. When I inspect an issue with a thumbnail, I can begin with how the grid presents the image. If the wrong set of photos appears, the album selection and data are a better starting point.

Music has its own adjustments for the offline library and the Now Playing screen. The library has to present a collection of tracks and albums, while the player gives one piece of artwork much more room. A missing cover can become especially obvious in the player, which is why the project also includes tools for preparing the media itself.

Other tweaks cover the keyboard, Control Center, status and volume displays, and the corners of the app switcher. I keep the source and compiled packages together because this device uses **armv7**. The build environment matters when revisiting an older tweak. The project uses **Theos** and **MobileSubstrate**, with Clang and the iOS 9.3 SDK for native utilities.

| Lock screen | Control Center |
| --- | --- |
| ![Landscape lock screen with album artwork and five playback controls](previews/lock.png) | ![Translucent Control Center over the lock screen with compact playback controls](previews/control-center.png) |

## How Photos handles a changing library

Consider a library with enough albums to fill several screens. The person holding the tablet can start typing a search, reverse the order of the albums and scroll to a different row while the device is still preparing images for the first screen. The album names, covers and statistics need to stay together through each of those changes.

### Finding an album by name

The album grid filters titles as the search field changes. It trims spaces and line breaks at the ends of the query and compares names without treating capitalization or accent marks as significant. Someone looking for an album called “Férias” can type “ferias” on the keyboard and still find it. That example matters on a tablet where entering an accented character can interrupt a quick search.

The grid also has a clear action and a way to dismiss the keyboard while keeping the query. Search and sort solve different problems here. I might remember a word in an album's name and want only matching results. On another day, I might simply want to browse the same collection in the opposite order. The controller saves the selected sort direction so it can restore that preference the next time the grid opens.

### Keeping covers with their albums

A scrolling collection view can reuse a cell that has moved off screen. Suppose a cell previously showed a holiday album and now needs to display a collection of drawings. The old cover may still be visible inside that cell, and the request for a better copy of the holiday image may still be running.

When the grid prepares the cell for reuse, it cancels the earlier image request and clears the displayed cover. The new request asks the Photos framework for an image sized for the cover, with the image filling its frame. An album without an available cover can use a placeholder. This is a different presentation choice from opening the photograph itself, where seeing the complete composition matters more than filling a square.

### Counting assets off the main thread

The album data component tracks collections by their local identifiers. That lets it associate a cover and statistics with the same collection even after the user changes the sort order. It also gives it a way to recognize an album encountered through more than one list.

Calculating storage totals involves more work than reading a name. The scanner can encounter the same asset in several albums. During the scan it keeps a record of sizes it has already obtained, keyed by asset identifier. Reusing a size avoids looking it up repeatedly while still letting each album include that item in its own total.

This has an important consequence for anyone reading the numbers. If a photo belongs to two albums, the photo contributes to both album totals. Adding those totals together would overstate how much space the distinct photos occupy. The numbers describe the contents of individual collections.

The component schedules its scan on a serial worker queue and passes updates back to the main thread. It can refresh when the photo library reports a change and when the app becomes active again. These are useful moments to reconsider cached results because an import or edit can happen while the grid is out of sight.

## Moving from thumbnails to the viewer

The full viewer manages a different timing problem. A person can swipe past several images before a large request finishes. If the first request happens to finish last, it can overwrite the image the person is actually trying to view.

The viewer associates a generation number with each load. Moving to another item advances that number. When an image arrives, the callback checks whether the viewer still exists and whether the number matches the current request. An older result can finish without changing the visible image. The same idea applies to a video that becomes ready after the viewer has moved on.

For a still image, the requested size uses twice the longer screen dimension as its limit. The image fits inside the available area with its proportions intact. A scroll view handles zooming, and the viewer can hide its controls for an unobstructed look at the picture. This gives the detailed view a separate set of priorities from the dense album grid.

### Two things that can move the video slider

During playback, a periodic observer asks for a progress update every fifth of a second. The user can also grab the slider and drag it to another point. If both paths update the position at once, the playback clock can pull the slider back toward the current frame while the user's finger is moving forward.

The controller marks the drag as active and leaves the slider position under the user's control. Releasing the slider triggers a seek to the chosen time and returns control to the regular updates. When changing media, the viewer stops the previous item and cancels outstanding work. These details make playback, seeking and moving to the next photo part of the same navigation sequence.

## Three routes from Linux to the tablet

| Content | Route | What needs to stay available |
| --- | --- | --- |
| Documents and books | USB file transfer | The cable during copying |
| Video for Kodi | Local HTTP streaming | The computer and network during playback |
| Music and artwork | Prepared batches for the native library | The library and import tools during preparation |

### A book that travels with the iPad

A watcher on Linux looks for the connected tablet and runs the file sync every 30 seconds while it is attached. One folder accepts general files. The books folder filters entries to PDF and EPUB. The transfer preserves nested folders and skips hidden paths and symbolic links. This lets me keep a collection organized by subject without copying unrelated files into the books directory.

The file copier uses Apple's **AFC** service over USB. Some maintenance and music tools use SSH separately. Keeping those routes distinct helps when a transfer needs investigation, since a successful document copy says little about whether a music helper is ready to run.

Consider a PDF that I copied yesterday and edited on the tablet. Today there is a revised file on Linux with the same name. The sync checks the contents using SHA-256. If both copies match, it can skip the transfer. If they differ, it derives a second filename from the incoming file's digest, preserving the version already on the iPad. If that alternative name also contains unexpected data, the tool reports the conflict.

For a new transfer, the copier first writes to a temporary file. It then reads the file back from the tablet and compares its digest with the one calculated during the copy. Only after the two agree does it rename the file to its final name. This adds a second read, but it gives a useful distinction between a transfer that started and a document that is ready to take away.

### A film that stays on the computer

Video takes a different route because an entire collection would consume space on the tablet. A small HTTP service on Linux makes a selected video folder available to Kodi over the local network. The iPad reads the film during playback, so the computer holds the main copy.

That choice changes what I can expect when I leave home. A PDF that has finished copying remains available after the USB cable comes out. A film being served by the computer depends on the connection for the rest of the session. Treating video as a stream also keeps large media files out of the regular document sync.

### An album that belongs in Music

For music, copying a file is only one part of the job. The native app needs library entries and artwork associated with the correct tracks. The preparation tools use Python, Mutagen and Pillow to process tracks in batches and keep the artwork alongside the music.

One step reads embedded artwork from an original track, applies the image's orientation and converts it to RGB. The tool makes a thumbnail that fits within 432 × 432 pixels, encodes it as JPEG and writes it into the destination track's cover metadata. It reopens the result to check that the artwork survived the write. This gives me a checkpoint before the batch reaches the tablet.

![Music in landscape with album artwork beside the transport controls](previews/music.png)

*The Now Playing screen gives the cover its own column and keeps the timeline and playback controls together on the right.*

### Choosing artwork for a batch

An audio file can contain several embedded pictures. The preparation script looks for a picture marked as the front cover. If the source includes pictures but none carries that designation, the script uses the first one. These choices matter when a release has both front and back artwork, or when an earlier tagging tool left the picture type unspecified.

The script starts with a temporary copy of the destination audio file. It can attach the prepared image to that copy, save the metadata and read it back before replacing the output. A source with no embedded artwork takes a separate path through the batch. It can still yield a track without forcing the tool to invent a cover or borrow one from a neighboring file.

There is another ambiguity when matching prepared files to an existing library. Two versions of the same recording might have different filenames, and an album release and a single can use different artwork. The mapping step groups candidate files and looks at their distinct cover data. A single shared image gives it a consistent choice. Different candidate covers leave a question about which release the library entry represents.

For example, imagine a playlist that includes a track from a compilation alongside the original album version. A match on the visible song title alone would tell me very little about which artwork belongs beside each entry. The mapping tools use recorded file digests and the library's persistent identifiers to connect the preparation work on Linux to tracks already known to the device.

The remaining import steps depend on an existing library, playlist mappings and helpers installed on the device. That makes the workflow specific to this setup. Preparing a new collection would require checking the library and mappings before reusing the import tools.

## What happens when the cable comes back

The Linux watcher keeps separate schedules for document transfer and device reporting. It checks the connection as it runs. On a new connection it performs the file work and captures inventory and battery readings. During a longer connection it continues checking for files on the short interval, while those additional readings are spaced about thirty minutes apart.

This separation is useful during an ordinary reading session. I can add a second book to the computer shortly after connecting the tablet and have it picked up on a later pass without waiting for the next battery sample. At the same time, the watcher avoids collecting the full inventory every thirty seconds just because the iPad is sitting on the cable.

The versioned filenames also matter during repeated passes. Suppose the original file on the iPad has been edited and the Linux copy has already arrived under a digest-based name. The next sync checks that alternative as well. If its contents match, the tool can move on without creating another copy of the same revision.

This is a one-way incoming file workflow. The computer prepares documents for the iPad, and a local edit on the tablet can coexist with an incoming revision. Deciding which text to keep in a document that has changed on both devices remains a human decision. The file copier has enough information to recognize identical bytes and preserve alternatives, but it cannot interpret the edits inside a book or a note.

## Recording a visual problem

A still image is useful for checking a misaligned control, but it loses the order of events around a gesture. For short visual checks, the Linux tools can collect a series of screen images and turn them into a variable-frame-rate recording. The capture loop records a timestamp for each frame using a monotonic clock. This matters when the time needed to retrieve one screen image differs from the time needed for the next.

The recording tool saves the frames temporarily and calculates their display durations from the measured intervals, with a minimum duration for very short gaps. It also pads the image to a square based on the longer dimension, keeping the screen centered. That gives a portrait screen and a landscape screen a common output shape without stretching the interface.

I use that kind of recording to inspect sequences such as entering an album, opening a photo and returning to the grid. It can show whether the wrong cover remained visible or a control moved unexpectedly between captured frames. The method samples the device through a connection, so its frame intervals should not be interpreted as a measurement of the tablet's native rendering speed. CPU readings and interface inspection answer different questions and remain separate diagnostic tools.

## Keeping a record of the setup

The Linux utilities also collect an inventory and battery readings when the tablet connects, with later readings taken at a slower interval than file synchronization. Separate diagnostic tools cover CPU measurements, interface inspection, screen captures and gesture tests. Some can change the layout or simulate touches, so I keep those experiments separate from the routine file transfer.

The archive preserves selected preferences, the home-screen layout, package records, theme resources, source and compiled tweaks. These records help relate a visual change to the software installed at the time. Personal media and device credentials stay outside the project. The archive documents a particular working environment without claiming to reproduce a complete iPad installation.
