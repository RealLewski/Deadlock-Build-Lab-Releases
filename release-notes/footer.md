## Install

1. Download `DeadlockBuildLab-Setup-{{VERSION}}.exe` from **Assets** below and run it.
2. Windows will warn that the publisher is unknown because the installer is not signed: choose **More info → Run anyway**.

Windows 10 or 11, 64-bit. No administrator rights needed. About 15 GB of free disk space for the match data.

## Already installed?

Press **Update now** in the bar at the top of the lab. It downloads this version, installs it and reopens the lab. Your settings and data are kept. Copies older than 1.2.0 update by running the new installer over the old one.

## First start

1. In Steam, right-click Deadlock → Properties → Launch Options and add `-condebug`.
2. In the lab, paste your Steam profile link on the setup card.
3. Leave Deadlock closed while the first data download runs. The card shows its progress.

## Good to know

- Not affiliated with or endorsed by Valve. Match data comes from the community service deadlock-api.com.
- The lab reads Deadlock's console log and the public spectator broadcast. It never reads or changes game memory or game files.
- Both full teams appear about a minute after a lobby forms, because the public broadcast starts that far behind the game. From 1.5.0 the heroes picked show within seconds, without teams.
