<p align="center">
  <img src="assets/LogoHorizontal.Black.png" alt="Saccadia Remote" width="640">
</p>

# Saccadia Remote

Saccadia Remote is a free remote desktop application for connecting to a computer from another
location. Personal, professional, and commercial use of the standard software is free of charge;
there is no paid-use tier or per-device fee. It is designed so that the servers which help devices
find each other do not need access to the contents of a remote session.

## Official service and software

Current package release: **0.4.176**. See [packages and checksums](packages/README.md).

Version 0.4.176 fixes frozen video in the Windows viewer after a host restart.
If no route is confirmed within 12 seconds, the Coordinator prioritizes available
server relays while continuing to check client routes.

Earlier releases improved Android LAN route publication, relay selection and bandwidth
re-evaluation, and video pacing and budget recovery. The UDP payload limit remains
1200 bytes. Remaining Wi-Fi freezes are still under investigation.

The Server packages include a static network map on the protected status page.
Press **Map** to capture current user, relay and server locations: online nodes
are green, inactive nodes grey. The button is disabled without a usable local
GeoIP database. Captures are not stored or refreshed automatically.
See [Network map](ADMINISTRATOR-GUIDE.md#network-map).

Android supports ID recovery through Google Play services Block Store.
After successful authentication, the app retains its signing identity for a later
reinstallation on the same device, user profile, package and signing identity.
Full uninstall/reinstall recovery was verified with Android backup disabled on the
test phone. Availability depends on the device and Play services implementation;
connection history and settings are not included. See [ID recovery](ANDROID-USER-GUIDE.md#install-and-keep-your-data).

Android offers Light, Dark, and System themes, with Dark as the default.
Theme changes preview immediately, including dropdown lists. Leaving changed settings
offers to save them or discard all edits and restore the previous theme.

Each server has its own stable Android package name. Server APK updates are separate
from Google Play updates, and incompatible update offers are filtered.
On supported Android devices, the system's keep-data option can preserve the profile
when reinstalling the same package with the same signing identity. Each Coordinator
also provides a public `/privacy` page linked from client settings; the bundled policy
template contains no operator personal data.


Desktop recent connections support nested groups, drag-and-drop, online/total counters, and
selective encrypted import/export. Android supports flat exchange and a two-column landscape main
screen. See the [user guide](USER-GUIDE.md#manage-recent-connections).

The Android viewer includes platform-specific shortcuts and a touchpad mode
saved separately for each remote computer. See the
[Android user guide](ANDROID-USER-GUIDE.md#touchpad-mode).

Version 0.4.175 fixed saved audio mute settings at connection startup and after
Windows/Linux session recovery. Muting also clears queued playback.
Version 0.4.174 added the active window's accessibility tree for Windows and Linux hosts.
The host controls sharing in **Settings → MCP Host**. See the
[User Guide](USER-GUIDE.md#read-the-active-windows-ui-tree).
The gateway also provides MCP initialization instructions and a connection-independent
`get_usage_guide` tool with the [AI usage skill](skills/saccadia-remote/SKILL.md),
covering connections, screenshot-based desktop control and authorized software tasks.
It retains the Windows privacy curtain fixes and coordinated file-transfer recovery.
See [Private Mode](USER-GUIDE.md#private-mode-on-the-host).
Windows and Linux clients include the session Console tab and local MCP gateway.
The Console tab keeps session navigation visible and provides a full-width output area with scrolling.
Both require explicit permission from the remote host; MCP access is disabled by default.
See the [MCP integration guide](MCP.md) for setup, host/viewer permissions, tools,
and examples; the [User Guide](USER-GUIDE.md#use-console-and-mcp-access) covers the Console tab.
The current viewer supports [Fit height desktop pages](USER-GUIDE.md#navigate-a-wide-desktop-with-fit-height):
windowed navigation uses side arrow panels; fullscreen navigation uses three-physical-pixel
edge buffers with a one-second delay and repeatable switching in both directions.
It also supports Enter in the remote ID field, reconnecting after a stale session, and
automatic retention of the current verified update installer. Update both clients for the
current display metadata and fixes. See the [User Guide](USER-GUIDE.md).
The Windows/Linux client supports English, Russian, German, French, Spanish, Brazilian
Portuguese, Italian, Turkish, Simplified Chinese, and Japanese. On first launch it saves
the system UI language automatically. Change it in Settings; after saving, choose Restart
to apply it now or Later to keep using the current language. This restart affects only
the GUI and opens the main window. See [language settings](USER-GUIDE.md#interface-language).
The Android viewer supports the same ten languages; its saved choice is applied
immediately. See the [Android user guide](ANDROID-USER-GUIDE.md).

The project's only official public Saccadia Remote server is
[SaccadiaRemote.com](https://saccadiaremote.com). It provides the client installer configured for
that service. If you want to use the official public server, check the address carefully and
download its client from that exact website.

Official Server, Edge, and ServerRelay distributions for running your own installation are
available only from this
[public Git repository](https://github.com/Saccadia-Remote/Saccadia-Remote-Public). Similarly named
sites, repositories, servers, and installers are not operated or endorsed by the project.

A client installer obtained from another source may be configured for an independent server and
therefore asks you to trust that server operator and that copy of the application. This is a normal
part of self-hosting, but it must not be confused with the official public server. You can also use
the Server, Edge, and ServerRelay packages from this repository to run an independent server for
your own users.

The screen, sound, keyboard and mouse input, clipboard, chat, and transferred files are encrypted
on one participating device and decrypted only on the other. Coordinator, Edge, and relay servers
handle connection setup or forward encrypted packets. They do not receive the session keys needed
to read those packets.

## Why this is safer than trusting a relay

Think of a relay as a courier carrying a locked parcel. It needs enough information to deliver the
parcel, but it does not have the key to open it. Using several relay paths can make a connection
more reliable without giving any relay access to the contents.

The infrastructure may still see ordinary network metadata, such as IP addresses, connection
times, and traffic size. Saccadia Remote protects session contents; it is not an anonymity service.

## Passwords stay on the participating devices

A remote-access password is not sent to the signalling server. The two devices use a
password-authenticated exchange to prove that they know the same password and to create session
keys. Saved authorization also relies on a secret held by the two devices, not only on a client ID
stored by the server.

For the strongest protection, configure a host password. A passwordless connection that relies
only on manual approval has to trust the signalling service to introduce the correct devices. This
limitation is explained in [Security](SECURITY.md).

## Why the service can remain free

Normal remote desktop video and audio are not processed or stored by a large central server. The
central infrastructure mainly handles small connection messages, while encrypted session traffic
uses direct or distributed relay paths whenever possible. This greatly reduces the server capacity
and bandwidth needed for idle users and ordinary sessions.

Free use applies to personal, professional, and commercial scenarios. It does not mean that
hosting, Internet access, electricity, or administration have no cost. The standard project does
not require a subscription, advertising profile, or sale of session data.

## Run your own server

Organizations and individual users can run their own Coordinator, Edge, and standalone server
relays. Server roles support Linux and Windows. A small installation can place Coordinator, the
first Edge, and a separate ServerRelay on the same machine, while a larger installation can add Edge
servers and server relays in other locations.

Each installation uses its own server identity. The supported backup and migration process can
preserve that identity when a server is moved. See [Self-hosting](SELF-HOSTING.md).

Download the Linux or Windows Server/Edge packages and follow the complete setup procedure in the
[Administrator installation guide](ADMINISTRATOR-GUIDE.md). Client installers remain specific to
the server that generates them and are downloaded from that server's management page.

## Important limits

End-to-end encryption does not protect a device that is already infected, an untrusted or modified
client application, or a person who was deliberately granted access. Install the application only
from a source you trust, protect the host with appropriate authorization, and keep another access
method for systems where remote availability is critical.

Saccadia Remote is under active development and is provided as-is, without a warranty or guaranteed
service level. See [Disclaimer](DISCLAIMER.md).

## Documentation

- [User guide](USER-GUIDE.md)
- [Android user guide](ANDROID-USER-GUIDE.md)
- [MCP integration and permissions](MCP.md)
- [How the system works](ARCHITECTURE.md)
- [Security and encryption](SECURITY.md)
- [Privacy](PRIVACY.md)
- [Self-hosting](SELF-HOSTING.md)
- [Server and Edge installation](ADMINISTRATOR-GUIDE.md)
- [Why the project can be free](FREE-AND-PUBLIC.md)
- [Frequently asked questions](FAQ.md)
- [Disclaimer and user responsibilities](DISCLAIMER.md)
