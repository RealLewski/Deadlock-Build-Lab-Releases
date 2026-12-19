# Project Eternus

A build lab for Deadlock on Windows (formerly Deadlock Build Lab): hero builds worked out from how abilities and items chain together and checked against match data, live match tracking, an in-game overlay with timers, and post-match reviews.

Not affiliated with or endorsed by Valve. Match data comes from the community service deadlock-api.com.

## Download

**[Download the latest installer](https://github.com/RealLewski/Deadlock-Build-Lab-Releases/releases/latest)** (21 MB, Windows 10/11, 64-bit). Every version is listed under [Releases](https://github.com/RealLewski/Deadlock-Build-Lab-Releases/releases).

Windows will warn that the publisher is unknown because the installer is not signed: choose **More info → Run anyway**.

## First start

1. In Steam, right-click Deadlock → Properties → Launch Options and add `-condebug`. The lab reads the game's console log to see which match you are in.
2. In the lab, open **Settings → Account** and paste your Steam profile link.
3. Leave Deadlock closed while the first data download runs. It is several gigabytes of disk space and takes a while.

## Updating

The lab tells you when a newer version is here. Press **Update now** in the bar that appears: it downloads the new version, installs it and reopens the lab. Your settings and data are kept.

## What it reads

- Deadlock's `console.log`, to detect matches.
- The public spectator broadcast and public match data, through deadlock-api.com.

It never reads or changes game memory or game files. The overlay is a separate click-through window drawn over the game. How Valve treats any third-party overlay is their decision; use it at your own judgment.
