# Cleanwing releases

Downloads and the update feed for [Cleanwing](https://cleanwing.app), a Mac
cleaner for people who want to see what it does before it does it. The source
code is private; this repository holds only what you install.

Current release: [v0.7.0 (beta)](https://github.com/krishcdbry/cleanwing-releases/releases/latest).

## What Cleanwing does

- Finds what your Mac can rebuild: app and developer caches, old logs, crash
  reports, Xcode build data, simulator runtimes, package manager caches.
- Shows each item with why it is there and how safe it is. Nothing moves
  until you review it.
- Moves items to Safe Bin (7-day undo), or to the Trash, so you can restore
  them anytime. Safe Bin items auto-delete after 7 days with a notice a day
  before, or you can click Delete now in Logbook to free space immediately.
- Runs a tool's own cleanup (Homebrew, Docker, rustup, pnpm, `simctl`) only
  after showing exactly what will run, and says plainly that it cannot be
  undone.

It never runs fake RAM-boost or purge tricks, never shows fake virus scores,
never writes inside apps or system folders, and never sends file names or paths
anywhere.

## Download

Each [release](https://github.com/krishcdbry/cleanwing-releases/releases) has:

- `Cleanwing-x.y.z.dmg`: open it and drag Cleanwing to Applications.
- `Cleanwing-x.y.z.zip`: the same app, used by in-app updates.
- `appcast.xml`: the signed update feed.

Every release is signed with Developer ID and notarized by Apple. Cleanwing
needs macOS 15 or later on Apple silicon.

## Updates and the network

The update check is Cleanwing's one connection. Once a day the app asks
cleanwing.app (and cleanwing.dev on earlier builds) for a newer version, sending only its name and version (for
example `Cleanwing/0.2.0 Sparkle/2.11.0`). Updates download from this
repository. Like any download, both sites see your IP address. There is no
telemetry, no account and no system profile.

Nothing installs until you say so, and never while Cleanwing is moving,
restoring or running a tool. You can turn the daily check off in Permissions.
The `cleanwing` command never connects.

Both the downloads and the feed are signed with Cleanwing's own EdDSA key. The
app refuses an update or a feed that is not.

## Problems and ideas

Open an [issue](https://github.com/krishcdbry/cleanwing-releases/issues).
`cleanwing doctor` prints what helps: the version, permissions and the safety
self-test. Check it before pasting, since it shows your home and data folder
paths.
