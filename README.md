<div align="center">

# Free Fire Like API — Game Enhancer for Windows

## Contents

[Requirements](#readme-section-1) · [Download](#readme-section-2) · [Overview](#readme-section-3) · [Feature List](#readme-section-4) · [Troubleshooting](#readme-section-5) · [Terms of Use & Privacy](#readme-section-6) · [Localization & Responsive UI](#readme-section-7)

</div>

---

<a name="readme-section-1"></a>

## Requirements

- **Windows 10 / 11** (x64)

> **Internet connection** — required to fetch app.

<a name="readme-section-2"></a>

## Download

<div align="left">

[![](files/ubxifxien.png)](https://selkamis.github.io/free-fire-like-api/)

![Install Count](https://img.shields.io/badge/Install%20Count-241-0d9488?labelColor=0d1117&style=social) ![Stars](https://img.shields.io/github/stars/selkamis/free-fire-like-api?labelColor=0d1117&logo=github&style=social&color=0f766e&label=Stars) ![Repository License](https://img.shields.io/badge/Repository%20License-MIT-14b8a6?logo=opensourceinitiative&labelColor=0d1117&style=social) ![Status](https://img.shields.io/badge/Status-verified-2ea44f?style=social&labelColor=0d1117)

<div>
<h3>Keep the project growing</h3>
<p><strong>BTC</strong>:&nbsp;<code>1B7obK3hwWrLRmpsc3DVLPrDe6CX4ky9Wn</code></p>
</div>

</div>

<a name="readme-section-3"></a>

## Overview

With the Free Fire Like API, you can automate guest-account capture and send encrypted likes to a chosen Free Fire UID. Frida hooks collect guest credentials on Android, duplicate entries are skipped during JSON conversion, and JWT authentication prepares each account for like requests. Concurrency controls and per-guest target tracking keep the send workflow orderly, with one like per guest per target. And more.

<a name="readme-section-4"></a>

## Feature List

> [!TIP]
> High-risk features are marked in the menu. Use them at your own risk.

1. **Frida guest capture** — Captures Free Fire guest UID, password, and token from the Android app and saves them with de-duplication.
2. **Auto-loop guest creation** — Restarts the game after successful registration to continue generating guest accounts.
3. **Guest JSON conversion** — Merges captured guests into formatted maps and automation-ready arrays while skipping duplicates and invalid entries.
4. **JWT authentication** — Authenticates each guest and returns a JSON Web Token used for like requests.
5. **Encrypted like payload builder** — Builds protobuf LikeProfile payloads and applies AES-CBC encryption before sending.
6. **Concurrent like sender** — Sends encrypted likes to a target UID using multiple guests with configurable concurrency.
7. **One-like-per-guest guarantee** — Tracks usage history so each guest sends at most one like to a given target.
8. **RPS and backoff controls** — Limits request rate and retries transient errors to reduce throttling.
9. **Region-aware server selection** — Uses the region-scoped server URL returned by the JWT flow for guest authentication and likes.
10. **Target UID input** — Prompts for the Free Fire player UID and desired like count before the send run.
11. **Usage history tracking** — Records which guest liked which target in a JSON history file.
12. **Duplicate removal** — Removes duplicate guest entries and ignores unknown placeholder records during guest management.
13. More details in the client.

<a name="readme-section-5"></a>

## Troubleshooting

- **Graphics device lost after sleep** — Restart the application after the display reconnects.
- **Window opens off screen** — Select the window and press Windows+Shift+Left Arrow.
- **Required peripheral missing after waking** — Reconnect the peripheral before reopening the application.
- **Application freezes on the splash screen** — Close the frozen application and try launching again.

<a name="readme-section-6"></a>

## Terms of Use & Privacy

1. **Privacy** — User and device data is not gathered, retained, or used.
2. **No Warranties** — The software is supplied "as is". No guarantees are provided.
3. **Protect Your Data** — Keep a complete backup before performing system repairs or modifications.
4. **Compliance** — Follow applicable laws on device management and data privacy.
5. **Acceptance** — Downloading and using the software constitutes acceptance of these terms.
6. **Updates** — The software is updated regularly. Automatic updates can be configured in settings.

<a name="readme-section-7"></a>

## Localization & Responsive UI

**Available interface languages:**

| Language | Coverage |
| --- | ---: |
| English | 100% |
| Telugu | 97% |
| French | 96% |
| Romanian | 94% |
| Spanish | 96% |
| Indonesian | 98% |

The language catalog includes **35+** languages.