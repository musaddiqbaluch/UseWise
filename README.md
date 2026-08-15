# 📱 UseWise

[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)](https://github.com/musaddiqbaluch/UseWise)
[![Platform](https://img.shields.io/badge/platform-Android-brightgreen.svg)](https://www.android.com/)
[![API](https://img.shields.io/badge/API-29%2B-brightgreen.svg)](https://android-arsenal.com/api?level=29)

**UseWise** is a privacy-first Android application that helps you understand your digital habits through clear, insightful usage statistics. No cloud, no tracking, no internet connection required — everything stays on your device.

<p align="center">
  <img src="ic_launcher.png" width="120" alt="UseWise Icon"/>
</p>

---

## 📸 Screenshots

<p align="center">
  <img src="UseWise-Preview1.png" width="200" alt="UseWise Preview 1"/>
  <img src="UseWise-Preview2.png" width="200" alt="UseWise Preview 2"/>
  <img src="UseWise-Preview3.png" width="200" alt="UseWise Preview 3"/>
</p>

---

## 🎯 What UseWise Does

UseWise gives you a clear picture of how you spend time on your phone:

- **📊 App Usage Tracking** — See which apps you use most, with precise percentage breakdowns.
- **📈 Daily, Weekly & Monthly Views** — Switch between time ranges to spot patterns in your digital behavior.
- **⬆️⬇️ Trend Indicators** — Quickly see if your usage is going up or down compared to the previous period.
- **🎨 Light & Dark Themes** — Automatically adapts to your system theme for a comfortable viewing experience.
- **⚡ Smooth & Responsive** — Built with performance in mind, with loading animations and smooth transitions.

---

## 🔒 Permissions & Privacy

UseWise requires **one permission** to function:

### `android.permission.PACKAGE_USAGE_STATS`
- **Why it's needed:** This permission allows UseWise to read which apps you're using and for how long. This is the core functionality of the app.
- **What we DO NOT do:** 
  - ❌ No data is ever sent to any server.
  - ❌ No internet connection is used or required.
  - ❌ No personal information is collected, stored, or shared.
  - ❌ No analytics, crash reporting, or tracking of any kind.
- **Your data stays on your device. Period.**

> 💡 **Note:** Android requires you to manually grant this permission through the system settings. UseWise will guide you through the process on first launch.

---

## 🔐 Privacy First

UseWise is built with a **zero-trust, zero-data philosophy**:

- **📡 Offline-Only** — The app runs entirely on your device with no internet connection.
- **🔒 No Data Collection** — We don't collect, store, or transmit any information.
- **📁 No Local Storage of History** — Usage data is queried directly from Android's built-in UsageStats API; we don't persist any historical data ourselves.
- **🧹 No Tracking** — No analytics, no crash reporting, no third-party SDKs.

This is not just a feature — it's the **core principle** of UseWise.

---

## 🛠️ Technical Details

| Aspect | Details |
|--------|---------|
| **Minimum SDK** | API 29 (Android 10) |
| **Target SDK** | API 37 (Android 17) |
| **Architecture** | MVVM with RecyclerView + ListAdapter |
| **Permissions** | `PACKAGE_USAGE_STATS` only |
| **Internet** | Not required — fully offline |
| **Theme Support** | Light & Dark (auto-detects system theme) |

---

## 📦 Download

- **GitHub Release:** [v1.0.0](https://github.com/musaddiqbaluch/UseWise/releases/tag/v1.0.0)

---

## 📄 License & Legal

**© 2026 Musaddiq Baluch. All Rights Reserved.**

This project is **closed source** and proprietary. The source code is provided for viewing purposes only.

- ❌ You may not copy, modify, distribute, or use any part of this project without explicit written permission from the author.
- ❌ You may not create derivative works based on this project.
- ✅ You may view the repository and its contents for reference purposes.

For licensing inquiries, please contact the repository owner.

---

## 👨‍💻 Developer

**Musaddiq Baluch**  
[![GitHub](https://img.shields.io/badge/GitHub-musaddiqbaluch-181717?style=for-the-badge&logo=github)](https://github.com/musaddiqbaluch)

---

## 🙏 Acknowledgments

- Android's `UsageStatsManager` API — the backbone of usage data collection.
- All users who value their privacy and want to understand their digital habits.

---

<p align="center">
  <strong>UseWise — Understand Your Digital Life. Privately.</strong>
</p>

<p align="center">
  <img src="ic_launcher.png" width="80" alt="UseWise Icon"/>
</p>

---

> 📝 **Note:** UseWise is not affiliated with, endorsed by, or connected to any third-party services. It is an independent, personal project focused on user privacy.
