# Privacy Policy for DuoBar

**Last updated:** December 17, 2026

DuoBar ("the app") is a macOS menu-bar utility developed by Teekam Suthar. This
policy explains what data the app accesses and, more importantly, what it does not
collect, store remotely, or share.

## Summary

DuoBar has no analytics, no usage tracking and no advertising, and never sells your
data. Everything DuoBar shows you is computed locally, on your Mac, using public Apple
system APIs, and stays there. DuoBar goes online on its own account in two cases only,
both up to you: a Speed Test when you start one, and a problem report when you agree to
send it (see below).

## What DuoBar reads, and why

DuoBar reads the following system information solely to display it to you in the
menu bar and popover, and to act on your own clicks:

- **Battery** — charge level, power source, charging state, time remaining, Low Power
  Mode, and battery health (maximum capacity and cycle count), via Apple's public
  power-source and IOKit APIs.
- **Wi-Fi** — connection state, signal strength, and whether a network path is
  available, via CoreWLAN and `NWPathMonitor`. To show the name of the network you
  are on and the networks around you, DuoBar asks for **Location** permission, because
  macOS treats Wi-Fi network names as location data. DuoBar uses that permission only
  to read network names: it never reads, stores or shares your location. If you
  decline, everything else keeps working and network names are simply not shown. When
  you join a network from DuoBar, the password you type is passed to macOS and, once
  the join succeeds, saved in your Mac's login keychain so DuoBar can rejoin that
  network for you later. It never leaves your Mac, and you can delete it at any time in
  Keychain Access (items labelled "DuoBar Wi-Fi").
- **Bluetooth** — whether Bluetooth is on, the names of your paired devices, whether
  they are connected, and their battery level where the device reports one, via
  IOBluetooth and CoreBluetooth. DuoBar connects or disconnects a device only when you
  click it, and never pairs with new devices.
- **Sound** — your audio output and input devices, output volume and mute state, via Core
  Audio, so you can see and change them from the popover. DuoBar never records or listens
  to audio.
- **Camera and microphone** — only whether a camera or your default microphone is in use
  by any app, via Core Media I/O and Core Audio, so DuoBar can briefly show it in the menu
  bar when one starts being used. DuoBar never turns on your camera or microphone, never
  sees or hears anything from them, and doesn't know which app is using them. It checks
  only while Moments are on, and keeps no record.
- **VPN** — only whether a VPN is connected, from your Mac's own list of network
  interfaces, so DuoBar can briefly show when one connects or disconnects, and on the
  Network page. DuoBar never sees what passes through your VPN.
- **CPU, GPU, Memory, Disk, Network** — local system counters read through public Apple
  APIs (host statistics, load averages, graphics and drive activity, volume capacity, and
  kernel interface counters), plus your Mac's local network address and the addresses of
  the router and DNS servers it uses. Network Activity reads existing traffic
  counters; it does not generate or inspect any network traffic itself, and DuoBar
  never contacts a server to find your public IP address.
- **Displays** — the names of your connected displays, their resolution, refresh rate,
  arrangement, HDR state and color profile, via Apple's public Quartz Display Services,
  so you can see and change them from the popover. DuoBar never captures, records or
  reads what is on your screen. **Keep Awake** asks macOS not to sleep the display while
  it is on.
- **Drives** — when an external drive is connected or ejected, its name, via Disk
  Arbitration, so DuoBar can briefly acknowledge it in the menu bar. DuoBar never reads
  the contents of any drive.

None of this data is stored outside your device or transmitted anywhere, except that a
problem report you agree to send says how many displays you have and their sizes, and which
of these readings DuoBar could or couldn't get, never what they were. Readings exist only in memory to draw the current indicator and popover, and disappear
when the app is closed.

## Speed Test

The Network page has a Speed Test. It runs only when you start it, and to measure your
connection it has to send test traffic over the internet: through macOS's own
`networkQuality` tool, which tests against Apple's servers, or, if that tool can't run,
by downloading and uploading test data with Cloudflare's speed test
(speed.cloudflare.com). Like any server you connect to, those servers see your IP
address. DuoBar sends them nothing but the test data: no identifiers and no information
about you or your Mac. The result is shown on screen only; it is not stored or sent
anywhere. How Apple and Cloudflare handle connections is covered by their own privacy
policies.

## Problem reports

If DuoBar crashes, freezes, or its menu bar icon stops working, it can offer to send a
report of the problem to its developer. You can also write one yourself with **Report a
Problem**. A report is sent only when you press **Send**, or if you have switched on
**Send problem reports automatically** in Settings, which is off to begin with and can be
switched off again at any time.

A report contains:

- what went wrong and when, and for a crash or a freeze, where in DuoBar's code it was and
  what macOS said about it
- your DuoBar version and whether you use Free, the Pro trial or Pro
- your Mac's model, its processor type and its macOS version, and whether Low Power Mode
  and accessibility settings that change how DuoBar looks or behaves (such as Reduce Motion
  or VoiceOver) are on
- the size, resolution and refresh rate of your displays, not their names
- DuoBar's settings: the metrics you chose, how the icon looks, what hovering and clicking
  do, and so on. How many profiles you have, not their names
- whether DuoBar is allowed to use Bluetooth and Location, and which metrics it could and
  couldn't read, never the readings themselves
- what the icon was doing, such as whether its popover was open, and how much memory DuoBar
  was using
- DuoBar's most recent events with their times: clicks on its icon, folds, popovers
  opening and closing, settings changing, DuoBar starting and quitting, displays being
  connected or disconnected, and the Mac's sleep and wake
- your note and your email address, only if you type them

It never contains the names of networks, devices, displays or drives, your location,
passwords, or any number that identifies you or your Mac. **See what's included** shows
the whole report before you send it.

Reports go to www.teekamsuthar.com, DuoBar's own website, and are used only to find and
fix problems in DuoBar and to answer you if you left an address. They are kept in a
private database and deleted after 90 days. Your IP address is not stored with a report;
to prevent abuse, a one-way hash of it is kept for up to an hour. To have a report deleted
sooner, write to the address below.

The list of recent events, DuoBar's settings as they last were, a note of where DuoBar was if
it crashed, and any report waiting to be sent, are kept in DuoBar's own folder on your Mac.

## Data storage

Your preferences — which metric is assigned to which slot, your appearance and hover
choices, and whether DuoBar launches at login — are stored locally in `UserDefaults` on
your Mac. This data never leaves your device and is not accessible to us or any third
party, apart from the settings listed above when you send a problem report.

## Purchases

DuoBar Pro is a one-time, non-consumable in-app purchase processed entirely by
Apple through StoreKit. DuoBar itself never sees or stores your payment
information. Entitlement status is verified directly with Apple's servers
(`Transaction.currentEntitlements`) each time the app launches; DuoBar does not
maintain its own purchase records or accounts.

## Third parties

DuoBar does not integrate any third-party SDKs, analytics services, or
advertising networks, and no data is shared for anyone else's use. The only servers
DuoBar ever contacts are Apple's, for purchases and for a Speed Test; Cloudflare's, only
when a Speed Test you start can't use Apple's; and DuoBar's own website, when you send a
problem report. The Speed Test servers receive the test traffic and your IP address, as
with any connection, and nothing else. DuoBar's website runs on Vercel and keeps reports
in an Upstash database; both only handle them on our behalf.

## Children's privacy

DuoBar does not knowingly collect any information from children. Problem reports
contain nothing that says how old the sender is, and an email address only if one is
typed.

## Changes to this policy

If this policy changes, the updated version will be posted here with a revised
"Last updated" date. Material changes will also be reflected in the app's App
Store release notes.

## Contact

Questions about this policy or DuoBar's data practices can be sent to:
**teekam.suthar1+duobar@gmail.com**
