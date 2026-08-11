<div align="center">

# 🎮 Retro Progress

**Unofficial companion app for [RetroAchievements](https://retroachievements.org)**

Track your progress, achievements, and level — directly on your Android phone.

[![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)](#-installation)
[![Version](https://img.shields.io/badge/version-1.1.3-blue)](#)
[![License](https://img.shields.io/badge/license-personal%20use-lightgrey)](#-license)

</div>

> ⚠️ **Unofficial application.** Retro Progress is not affiliated with, endorsed by,
> or sponsored by RetroAchievements. The "RetroAchievements" trademarks belong to
> their respective owners.

---

## 📸 Screenshots

<div align="center">
  <img src="dashboard.png" alt="Dashboard" width="200" height="400" />
  <img src="Explore.png" alt="Explore" width="200" height="400" />
  <img src="Profile.png" alt="Profile" width="200" height="400" />
  <br />
  <sub>Dashboard · Explore · Profile</sub>
</div>

---

## ✨ Features

- 👤 **Profile & stats** — hardcore / softcore points, level, world rank.
- 🏆 **Level system** — ranks and divisions calculated from your progress.
- 🎯 **Achievement tracking** — your recently played, completed, and mastered games.
- 🔍 **Game catalog browsing** — browse by console and search for a game
  (accent-insensitive search).
- 📄 **Detailed game sheet** — full achievement set with rarity, type
  (progression / win condition / missable), points, and supported files (hashes).
- 🔔 **Watchlist** — follow sets still _in development_ and receive a notification
  as soon as their achievements are published.
- 📸 **Share cards** — generate beautiful progress cards, a "trophy wall,"
  or one of your lists to share on social media.
- 📰 **RetroAchievements news** — official site news directly in the app.
- 🎨 **Color palettes** — a dozen themes, from the subtlest to the most neon.
- 📱 **Android home widgets** — last played game, player stats, and next achievement being hunted.
- 🌐 **Multilingual** — French, English, Spanish, German, Portuguese (BR), Japanese, and Arabic
  (with full right-to-left layout for Arabic).
- ✈️ **Offline mode** — persistent cache + haptic feedback.

---

## 📥 Installation

1. Go to the **[Releases](../../releases)** tab of this repository.
2. Download the **`.apk`** file of the latest version.
3. On your phone, open the file and allow installation from
   "unknown sources" if Android asks.
4. Open the app and log in (see below).

**Requirements:** Android **7.0** or higher.

> ℹ️ Since the APK is not distributed via the Play Store, Android may display a
> warning during installation: this is normal for a sideloaded app.

---

## 🔑 Login

The app requires your **RetroAchievements web API key**:

1. Log in at [retroachievements.org](https://retroachievements.org).
2. Go to **Account Settings → "Keys" section → _Web API Key_**.
3. In the app, enter your **username** + your **web API key**.

> 🔒 Your key is stored **only on your device**, in the system's secure vault
> (Android Keystore). It is never sent anywhere other than RetroAchievements
> to read **your** account data.

---

## 🛡️ Privacy

- **No data collected** by the publisher: no analytics, no ads, no third-party account.
- **Local storage only**: API key, watchlist, and preferences stay on your device.
- **Only external recipient**: RetroAchievements, for your own requests (via HTTPS).
- **100% local notifications**: no push servers, no device tokens.
  The app polls RetroAchievements itself and displays the alert on your phone.
- **Uninstall / logout**: deletes the key and cache.

---

## ❓ FAQ

**Is the app free?** Yes, it's a free personal project.

**Is my data safe?** The API key stays on your phone.
You can revoke it at any time from your RetroAchievements account.

**Why isn't the source code available?** This repository only distributes
the compiled application. The source code is not published.

**Is there an iOS version?** The app is developed for iOS and Android, but only
the Android APK is distributed here.

---

## 📜 License

Application provided for **personal use only**. The source code is not published.
"RetroAchievements" and associated trademarks belong to their respective owners.

<div align="center">
<sub>Made with ❤️ for the RetroAchievements community — unofficial application.</sub>
</div>
