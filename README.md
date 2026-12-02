<img style="text-align: center;" width="494" height="227" alt="Logo-big" src="https://github.com/user-attachments/assets/fb46d097-ae6f-425c-b87c-c8dafb2e1a5a" />


# 🧹 Makhama | System Optimizer & Updater

**Makhama** is a lightweight, modern, and all-in-one Windows maintenance utility designed to keep your PC clean, fast, and up-to-date with a single click. Built with C# (.NET 8) and a sleek Dark Mode UI supporting both **English** and **Arabic**.

![Makhama Preview](<img width="940" height="550" alt="sc01" src="https://github.com/user-attachments/assets/4788c197-c463-46e7-9f7e-0838046d531e" /><img width="940" height="550" alt="sc02" src="https://github.com/user-attachments/assets/ef89e258-79e5-4ff9-bdb3-ebc662c634d4" />
<img width="940" height="550" alt="sc03" src="https://github.com/user-attachments/assets/ef8ff301-bf03-482a-b176-097c16cd0adb" />
.png)

## ✨ Key Features

- **🧹 Smart Junk Cleaner:** Safely scans and removes User Temp files, Windows System Temp, Recycle Bin contents, and Browser Cache (Chrome & Edge) while calculating actual freed disk space.
- **🔌 Driver Updater:** Connects directly to Microsoft's official Windows Update API (`WUApiLib`) to detect and install missing or outdated hardware drivers.
- **📦 Software Updater:** Leverages Windows Package Manager (`Winget`) to silently scan and upgrade all installed third-party applications in the background.
- **🪟 Windows OS Updates:** Checks, downloads, and installs official Windows system updates selectively.
- **🌐 Bilingual Interface:** Instant switching between **Arabic** and **English** with persistent language memory.
- **🔄 Built-in Auto-Updater:** Checks GitHub releases directly from the app to keep your version always up-to-date.

## 🚀 Getting Started

1. Download the latest release (`Makhama.exe` or `MakhamaSetup.exe`) from the **[Releases](../../releases)** page.
2. Run the application as **Administrator** (required for system temp cleaning and driver/Windows updates).
3. Select your preferred language in the **ABOUT** tab and start optimizing!

## 🛠️ Tech Stack

- **Language:** C# (.NET 8.0 Windows Forms)
- **APIs & Engines:** Windows Update Agent (`WUApiLib`), `Winget` CLI, Shell32 API
- **UI/UX:** Custom Dark Theme with embedded Cairo typography

---
*Dedicated to **Fahad Al-Khater** — Developed with passion by Ghassan © 2026.*
