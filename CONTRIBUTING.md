# Contributing to This Fork

This repository is the Rider-tested CodeTour fork maintained at
[jacklaplante/CodeTour](https://github.com/jacklaplante/CodeTour). The original project remains available as
[LefterisXris/CodeTour](https://github.com/LefterisXris/CodeTour).

Contributors with write access may push focused, tested changes directly to this fork's `main` branch. Do not push
fork-specific work to the `upstream` remote.

## Set Up Another Computer

Install Git and JDK 17, then clone the fork:

```powershell
git clone https://github.com/jacklaplante/CodeTour.git
cd CodeTour
git remote add upstream https://github.com/LefterisXris/CodeTour.git
```

Before starting work on either computer, synchronize it:

```powershell
git switch main
git pull --ff-only origin main
```

Push finished work before switching computers so the other checkout can pull it cleanly.

## Build and Install the Fork in Rider

From the repository root, run:

```powershell
.\gradlew.bat test buildPlugin verifyPlugin --no-daemon --console=plain
```

The installable archive is written to `build/distributions/CodeTour-<version>.zip`.

In Rider:

1. Open **Settings > Plugins**.
2. Open the gear menu and choose **Install Plugin from Disk**.
3. Select the generated ZIP.
4. Restart Rider when prompted.

Repeat these steps after rebuilding the plugin on either computer.

## Make a Change

Work directly on `main`, as requested for this small fork:

```powershell
git switch main
git pull --ff-only origin main
# Edit the plugin.
.\gradlew.bat test buildPlugin verifyPlugin --no-daemon --console=plain
git add <changed-files>
git commit -m "Describe the change"
git push origin main
```

Keep commits focused, update `CHANGELOG.md` for user-visible behavior, and preserve the existing three-space Java
indentation and 120-character line limit.

## Pull Changes from the Original Project

Only do this when the fork needs an upstream change:

```powershell
git fetch upstream
git merge upstream/main
.\gradlew.bat test buildPlugin verifyPlugin --no-daemon --console=plain
git push origin main
```

Resolve conflicts in favor of the fork's Rider selection-range and repository-relative navigation behavior unless the
upstream change deliberately replaces it.
