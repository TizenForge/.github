TizenForge makes open-source apps and tools for Samsung TVs with Tizen. The reference TV is a Samsung S90C with Tizen 7. The website is [tizenforge.github.io](https://tizenforge.github.io/).

To start, read [Set up your TV](https://tizenforge.github.io/setup.html). It installs TizenForge on your TV with one command: `tizenforge setup`.

For questions and help, join the [TizenForge Discord server](https://discord.gg/9puTnDfnQv). To report a problem, [open an issue](https://github.com/TizenForge/tizenforge/issues).

| Repository | Content |
|---|---|
| [tizenforge](https://github.com/TizenForge/tizenforge) | Sets up the TV, and builds, installs and starts apps from a Linux PC |
| [loader](https://github.com/TizenForge/loader) | The toolchain and the host that make a Rust library into a TV app |
| [platform](https://github.com/TizenForge/platform) | Rust crates and templates for native TV apps |
| [launcher](https://github.com/TizenForge/launcher) | A Home app for your apps, live TV and the HDMI inputs |
| [system](https://github.com/TizenForge/system) | Startup, which opens the Home app that you chose, and the background service for the Android app installs, the DRM modules, the clock and the Home key |
| [root](https://github.com/TizenForge/root) | Gives TizenForge apps root access that stays after a restart |
| [firewall](https://github.com/TizenForge/firewall) | Controls which TV apps can connect to the internet |
| [sshd](https://github.com/TizenForge/sshd) | An SSH server for your TV, with SFTP, Python 3 with pip, and strace |
| [sdb](https://github.com/TizenForge/sdb) | The client for the developer connection (SDB) of the TV |
| [addons](https://github.com/TizenForge/addons) | Optional features: HDMI Passthrough and USB Ethernet |
| [android-translation-layer](https://github.com/TizenForge/android-translation-layer) | Runs Android TV apps on the TV, as Tizen packages |
| [apk-wrapper](https://github.com/TizenForge/apk-wrapper) | Makes a signed Tizen package from an Android APK |
| [retro](https://github.com/TizenForge/retro) | Packs a retro game that you own as a TV app |
| [art-standalone](https://github.com/TizenForge/art-standalone) | The Android runtime, a fork of art_standalone |
| [bionic-translation](https://github.com/TizenForge/bionic-translation) | Loads native Android libraries, a fork of bionic_translation |

Most of the code and the documentation were written with AI tools. TizenForge is an independent project. Samsung, Google and The Linux Foundation do not make, approve or support it. Samsung is a trademark of Samsung Electronics Co., Ltd. Tizen is a trademark of The Linux Foundation. Android and Google Play are trademarks of Google LLC. Other names are trademarks of their owners. The projects are under GPL-3.0-only. The forks keep the licenses of their upstream files. The crate `tizenforge-jpeg2000` of platform is under Apache-2.0 OR MIT.
