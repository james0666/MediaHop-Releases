# MediaHop

## IMPORTANT — NO CONTENT PROVIDED

**MediaHop is a media player only. It is not an IPTV service or content provider.**

MediaHop does not and will not provide:

- Live television channels.
- M3U files or playlists.
- IPTV subscriptions or provider recommendations.
- Stream URLs.
- Movies, television shows or other media content.

**Do not request any of the above. These requests will not be fulfilled. There are no exceptions.**

Users are responsible for sourcing their own legally accessible content.

---

## About MediaHop

MediaHop is a lightweight Android media player for watching media from your own remote server or a user-supplied local M3U playlist, on your phone or a compatible TV.

**Find something to play, choose where to watch it, and switch between devices without starting over.**

MediaHop does not require Plex, Jellyfin, Emby, Docker, a database or server-side transcoding.

### Why MediaHop Exists

MediaHop started with an existing remote server, an Android phone and a television. The media was already there; what was missing was a convenient way to browse it and play it on either device.

Rather than setting up another server or maintaining a separate media library, MediaHop was developed to work with the existing files and folder structure.

It offers a different approach for people who value simplicity and playback over artwork and extensive library presentation.

## What MediaHop Does

- Browse and search media on your own server.
- Open, browse and search local M3U playlists.
- Play media directly on Android using Media3 / ExoPlayer.
- Stream media to compatible DLNA / UPnP televisions through your phone.
- Switch normal-file playback between the phone and TV while retaining the playback position where supported.
- Create persistent playlists with automatic progression.
- Continue compatible TV playback and playlist progression while the phone screen is off.
- Save bookmarks for unfinished media.
- Control playback and seeking from your phone.

## Installation

Download the current APK from the **Releases** section of this repository.

Android may ask for permission to install apps from an external source. Only install builds obtained directly from the official MediaHop repository.

To update an existing installation, install the new APK over the existing app instead of uninstalling or clearing its data. You may need to sign in again.

Release-specific changes and limitations are documented in the corresponding release notes.

## Getting Started

### Playing Media From Your Own Server

You will need a web server with PHP enabled and media files that PHP can read.

1. Configure the supplied MediaHop `media.php` helper on your own server.
2. Open MediaHop and enter the complete HTTPS URL to the helper. HTTP server URLs are not supported in the current app.
3. Sign in if your server requires authentication.
4. Browse or search your media.
5. Select a file or add media to a playlist.
6. Play on your phone or a compatible TV.

The PHP helper and detailed server setup instructions are in the [MediaHop_Server](MediaHop_Server/) folder.

MediaHop supports HTTP Basic Authentication and its own optional server login. Use HTTPS for the MediaHop server connection and appropriate web-server access controls for private media. The PHP helper does not protect files served through unrelated direct web-server URLs.

### Playing a Local M3U Playlist

1. Open the M3U section in MediaHop.
2. Select a playlist file using the Android file picker.
3. Browse or search the loaded channels.
4. Select your playback target and choose a channel.

MediaHop can make limited reconnect attempts when a live stream fails, but it will not reconnect indefinitely.

**M3U playback depends on the source itself.** An unavailable, unstable or incompatible channel may not play correctly. MediaHop cannot fix a failing provider's stream or improve its original quality.

### Connecting to a TV

Your phone and television must be on the same accessible local network. The TV must support compatible DLNA / UPnP renderer functionality.

- **No TV found:** use phone playback.
- **One TV found:** MediaHop can connect automatically.
- **Multiple TVs found:** choose the television you want to use.

When connected and idle, a compatible TV can display the MediaHop Ready to Play screen. Select your media to begin playback.

The phone remains part of the TV streaming path. You can use other apps or turn the phone screen off, but force-closing MediaHop or losing the network may interrupt playback.

## Playlists and Bookmarks

Add server media to a playlist to play items in sequence. MediaHop remembers the playlist and can automatically begin the next file when the current item finishes naturally.

- **Next:** advance one playlist item.
- **Previous:** tap once to restart the current item; double-tap to go back one item.
- **Stop Everything:** stop active playback.

A bookmark saves the position of an unfinished server media file. Select a bookmarked file to choose **Resume**, **Start Over** or **Cancel**. Bookmark indicators appear beside saved media.

MediaHop stores up to 30 unfinished bookmarks, requires 60 seconds of qualifying playback for a new bookmark, and expires bookmarks after 14 days. Automatic playlist progression starts the next file from the beginning.

## Compatibility and Limitations

- Android phone playback depends on the device and supported codecs.
- TV playback and controls depend on the television's DLNA / UPnP implementation and media support.
- Samsung, LG and Hisense televisions have been used in development testing. This does not guarantee compatibility with every model.
- MediaHop does **not** transcode media. A listed file may still be incompatible with the selected device.
- Network interruptions, server availability and Android battery-management restrictions can affect playback.
- Live streams may not support seeking or timestamp resume.
- Current releases focus on remote-server playback. Local-only home-server operation without internet access is not a confirmed supported configuration.

MediaHop remains in active development and compatibility testing.

## Reporting Problems

Report MediaHop issues through the **Issues** section of this repository.

Include your MediaHop version, Android phone model and version, TV model if applicable, the media type and a description of what happened.

Use **Send Diagnostic Log** in Settings to share relevant diagnostic files. Review them before posting publicly and remove sensitive server information, credentials or protected URLs.

---

## Content and Support Policy

MediaHop support is strictly limited to the application and its functionality.

MediaHop cannot guarantee the reliability, availability, quality or compatibility of third-party streams. Issues originating from external content providers must be addressed with those providers.

Requests for M3U files, live channels, stream URLs, IPTV subscriptions or other media content will not be entertained.

**MediaHop provides the player. You provide the content. This policy is non-negotiable.**
