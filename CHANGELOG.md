# Changelog

Every version of Scalefy Workspaces. Installed apps offer new versions on their own, with an
**Update** button; downloads are in [Releases](https://github.com/iamtulioleite/Scalefy-Workspaces/releases).

## 0.2.6 — 22 December 2026

- **Workspaces no longer close on their own** after macOS or app updates. Claude now opens
  independently of the Dock shortcut and of Scalefy Workspaces, so a workspace keeps running when
  either one quits or updates.
- **No surprise changes when a permission flickers**: a brief change in Accessibility after an
  update no longer quits or switches the Dock shortcuts, and an open workspace's shortcut is never
  quit.
- Each time a workspace closes, the app's log notes whether it was asked to, to trace any
  unexpected close.

## 0.2.5 — 8 December 2026

- **Reports tell plan use apart from API cost**: workspaces on an API key show an estimated API
  cost; workspaces on a Claude plan (Pro, Max, Team) show their use at API prices only as a
  reference, never added to the cost.
- Plan or API is **detected from each workspace's Claude Code sign-in**, and you can change it per
  workspace in Reports.

## 0.2.4 — 7 December 2026

- **Reports**: Claude Code token usage per workspace by day, week or month, with an estimated cost.
  Off until you turn it on; only token counts, model and time are read, on your Mac.
- **Simpler Settings**: links and the Claude Code command now live in each workspace, with a new
  Advanced tab for the rest.
- **About Scalefy Workspaces** in the menu bar, and suggestions open in their own window.
- GitHub accounts refresh on their own when you come back to the app.

## 0.2.3 — 3 December 2026

- Your **workspace picture on Claude's Dock icon**, appearing and fading with the Dock. Choose
  between this Dock badge (the default) and a separate Dock icon per workspace, with a preview in
  Settings.
- **Permissions are requested once at install**, in a single guided window.
- **A GitHub account per workspace**: see which account each workspace uses, and connect or switch
  it.

## 0.2.2 — 3 December 2026

- **Runs on Intel Macs too**: one download for Apple silicon and Intel.

## 0.2.1 — 2 December 2026

- **Suggestions**: send improvement ideas from the app (Settings → Suggestions, or the menu bar).
- **Public roadmap**: see what's planned and vote for the ideas you want most.

## 0.2.0 — 2 December 2026

- **Updates**: a notification and an **Update** button when a new version is out; one click
  installs it and reopens the app. Every update is signed.
- **Workspace pictures** on the Dock shortcut and the window label.
- The workspace's **name shows briefly** when you switch windows.
- Developer website link and MIT License.

## 0.1.0 — first version (not published)

- Workspaces with their own Claude sign-in, chats, settings, MCP servers and extensions.
- A Dock shortcut and a Claude Code command per workspace.
- Quick switcher, per-workspace shortcuts, focus mode and open at login.
- Folder bindings for Claude Code, Shared and Isolated workspaces, a shared skills library.
- Link routing for `claude://` links, with rules.
- Templates, settings export and full backup, health check with repair, safe offboarding.
