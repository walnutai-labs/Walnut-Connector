# Walnut Connector

Walnut Connector is the WalnutAI app you install on your own computer. It lets
Walnut run its test tools on that computer, such as a browser and the API caller,
over one outgoing connection to Walnut. The connector itself contains no AI.

## Download

Pick the installer for your computer on the
[Releases](https://github.com/walnutai-labs/Walnut-Connector/releases) page.

| Computer | File |
| --- | --- |
| Windows (64-bit) | `WalnutConnector-Setup-<version>.exe` |
| Mac with Apple Silicon | `WalnutConnector-<version>-macarm64.dmg` |
| Mac with an Intel processor | `WalnutConnector-<version>-macx64.dmg` |

Releases marked **Pre-release** (a version with a suffix, such as `-dev.1`) are
internal test builds. Use the release marked **Latest** unless WalnutAI asked you
to try a test build.

## First start

The installers are not yet signed with a certificate, so your system asks before
it opens them.

- **Windows:** on "Windows protected your PC", choose **More info**, then
  **Run anyway**.
- **Mac:** open the disk image and drag Walnut Connector to Applications. If
  macOS refuses to open it, go to **System Settings > Privacy & Security** and
  choose **Open Anyway**.

## About this repository

This repository holds the installers and the workflow that builds them. The
source code is kept elsewhere and is not public. The software is proprietary;
see [LICENSE](LICENSE).
