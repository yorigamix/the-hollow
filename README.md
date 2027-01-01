<div align="center">

<img src="art/banner.jpg" alt="THE HOLLOW: Five Nights of Devotion" width="100%">

<p><em>Five nights inside Mizuki's Japanese house. She remembers where you hid.</em></p>

<p>
  <img src="https://img.shields.io/badge/Version-V0.9.7.2-9e3226?labelColor=12100e" alt="Version V0.9.7.2">
  <img src="https://img.shields.io/badge/Windows-9e3226?labelColor=12100e" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-9e3226?labelColor=12100e" alt="Linux">
  <img src="https://img.shields.io/badge/Android-11%2B-9e3226?labelColor=12100e" alt="Android 11+">
  <img src="https://img.shields.io/badge/1--4-players-9e3226?labelColor=12100e" alt="1-4 players">
</p>

<p>
  <a href="https://thehollow.yorigami.top/">Website</a> |
  <a href="https://thehollow.yorigami.top/wiki/">Wiki</a> |
  <a href="https://thehollow.yorigami.top/demo/">Browser demo</a>
</p>

</div>

## The invitation

Three weeks ago, a quiet girl named Mizuki started talking to you and asked you to dinner on a Friday afternoon at a little café by the river. She already knew your window table and your coffee order before you arrived, and by sunset she had talked you into visiting her family's house. While she makes tea, you find a door she did not want you to open: hundreds of photographs of you at work, at home, and asleep.

## Download

| Platform | File | Size | Needs |
| --- | --- | --- | --- |
| Windows | [TheHollow-V0.9.7.2-Windows.exe](https://github.com/yorigamix/the-hollow/releases/download/v0.9.7.2/TheHollow-V0.9.7.2-Windows.exe) | 719 MB | Windows 11 64-bit, 4 GB RAM |
| Linux (Debian / Ubuntu) | [TheHollow-V0.9.7.2-Debian.deb](https://github.com/yorigamix/the-hollow/releases/download/v0.9.7.2/TheHollow-V0.9.7.2-Debian.deb) | 652 MB | Debian 12 / Ubuntu 24.04 |
| Chromebook | [TheHollow-V0.9.7.2-Chromebook.deb](https://github.com/yorigamix/the-hollow/releases/download/v0.9.7.2/TheHollow-V0.9.7.2-Chromebook.deb) | 542 MB | Chromebook with Linux, 4 GB RAM |
| Android | [TheHollow-V0.9.7.2-Android.apk](https://github.com/yorigamix/the-hollow/releases/download/v0.9.7.2/TheHollow-V0.9.7.2-Android.apk) | 598 MB | Android 11 or newer, ARM64 or x86-64 |

On Windows and Linux, the first launch writes a picture cache of about 300 MB in your player data folder. Allow that much extra space.

## Install

<details>
<summary>Windows</summary>

Run `TheHollow-V0.9.7.2-Windows.exe`. Because the executable is unsigned, Windows SmartScreen may show a warning; select **More info**, then **Run anyway**. The game unpacks its data on startup, so allow a moment for the first load.

</details>

<details>
<summary>Linux (Debian, Ubuntu, Chromebook)</summary>

Copy the `.deb` file into your Linux environment and install it from a terminal in that folder:

```sh
sudo apt update
sudo apt install ./TheHollow-V0.9.7.2-Debian.deb
```

On a Chromebook, use `./TheHollow-V0.9.7.2-Chromebook.deb` instead. Once installed, launch `the-hollow` or open it from your application menu. Requires Python 3.11+, OpenGL, and GLU.

</details>

<details>
<summary>Android</summary>

Open `TheHollow-V0.9.7.2-Android.apk` (build 41) on your device. If prompted, allow installs from that app once. If an older version is already installed, choose **Update** to keep your progress (uninstalling erases app data).

</details>

## What waits inside

- **A three-floor Japanese house**: 29 indoor rooms across the ground floor, the second floor behind the boarded door, and the basement, plus the garden, Garden House, and koi pond bridge. Every room has a hiding place, and there are 22 places to crawl under.
- **She learns your habits**: Mizuki hears running, doors, and breaking glass, notices flashlights, checks under beds and tables, lays traps from night three on Normal, and remembers if you keep returning to the same hiding spot.
- **Five nights and three ways out**: Survive until dawn while unlocked doors, restored power, and discoveries carry across nights. One of the three exits (the main gate, the garage car, or the drainage tunnel) is always wrecked before you wake up.
- **Notes read aloud**: Uncover eight handwritten documents voiced by the people who wrote them, alongside 18 small details around the house and six endings.
- **Epilogue · Daily Life** is a new visual novel that opens after the **FOREVER TOGETHER** ending.
- **Solo or co-op rescue**: Go in alone offline or bring up to three friends. In solo play, getting caught ends the night. In co-op, she carries you to the Holding Cells, where a teammate can free you with the Cage Key.
- **Watch the house, not just the dark**: Switch between first and third person, enable the camcorder filter, check security cameras, hold closed doors shut, and read a map that only shows rooms your group has entered, never her.

## Pictures

| | |
| :---: | :---: |
| ![Café date](art/shot1.jpg) | ![Bedroom at night with torch](art/shot2.jpg) |
| ![The cracked phone](art/shot3.jpg) | ![After dark](art/shot4.jpg) |

## Play together

Play solo offline or with 1 to 4 players in the same house. Windows, Linux, Chromebook, and Android all share lobbies on the same local network or over the internet using **UDP 7777**. Protocol 10 allows V0.9.7.2, V0.9.7.1, V0.9.7, V0.9.5, V0.9.3, and V0.9.1 to play together.

## Check your download

Download [SHA256SUMS.txt](https://github.com/yorigamix/the-hollow/releases/download/v0.9.7.2/SHA256SUMS.txt) into the same folder as your package and verify the hash before installing.

PowerShell (Windows):

```powershell
Get-FileHash .\TheHollow-V0.9.7.2-Windows.exe -Algorithm SHA256
```

Compare the printed hash with the matching line in `SHA256SUMS.txt`.

Linux:

```sh
sha256sum -c --ignore-missing SHA256SUMS.txt
```

## Credits and rights

Made by YORIGAMIX. THE HOLLOW: Five Nights of Devotion is a personal, non-commercial project, still in development.

Third-party assets belong to their respective authors; see [CREDITS.md](CREDITS.md). Do not re-upload these downloads or extract assets from the game.
