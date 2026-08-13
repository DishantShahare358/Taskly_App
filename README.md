<div align="center">

<img src="assets/images/asset_component_004.png" alt="Taskly Logo" width="100"/>

# Taskly

### Plan. Track. Achieve.

**A beautiful, feature-rich task management app built with Flutter**

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.x-0175C2?logo=dart)](https://dart.dev)
[![Supabase](https://img.shields.io/badge/Supabase-Backend-3ECF8E?logo=supabase)](https://supabase.io)
[![Firebase](https://img.shields.io/badge/Firebase-Auth-FFCA28?logo=firebase)](https://firebase.google.com)
[![Riverpod](https://img.shields.io/badge/Riverpod-State_Management-00B4D8)](https://riverpod.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## 📱 Overview

**Taskly** is a cross-platform productivity app that helps you organize, track, and complete your tasks with ease. It features a clean, modern UI with dark/light mode support, real-time sync via Supabase, Google Sign-In, push notifications, calendar integration, and much more.

---

## 📥 Download APK

> Try Taskly directly on your Android device — no build required!

[![Download APK](https://img.shields.io/badge/Download-APK-brightgreen?style=for-the-badge&logo=android)](https://drive.google.com/file/d/1eG5aeD8_EymNrYG7B4DHI2Ix2k5rVX6a/view?usp=sharing)

---

## ✨ Features

- 🔐 **Authentication** — Email/password & Google Sign-In (Firebase Auth + Supabase)
- 📋 **Task Management** — Create, edit, delete, and categorize tasks with labels, priorities, and due dates
- 📊 **Dashboard Stats** — Live counts of total, in-progress, and completed tasks
- 📅 **Calendar View** — Visualize tasks on a monthly/weekly calendar
- 🔔 **Push Notifications** — OneSignal + local notifications with timezone support
- 🎨 **Dark / Light Mode** — Seamless theme switching persisted locally
- 🔍 **Filter & Sort** — Filter by status, priority, category, and more
- 👤 **User Profile** — View and manage profile with avatar support
- 📶 **Offline Aware** — Connectivity detection with graceful fallback
- ⚡ **Shimmer Loading** — Polished skeleton loading states throughout
- 📱 **Responsive Layout** — Adapts beautifully from phone to tablet

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | Flutter 3.x (Dart 3.x) |
| **State Management** | Flutter Riverpod 2.x |
| **Backend / Database** | Supabase (PostgreSQL) |
| **Authentication** | Firebase Auth + Google Sign-In |
| **Local Storage** | Hive + SharedPreferences |
| **Push Notifications** | OneSignal + flutter_local_notifications |
| **UI Components** | table_calendar, animate_do, shimmer, cached_network_image, flutter_svg |
| **Networking** | http, connectivity_plus |
| **Utilities** | intl, uuid, timeago, flutter_dotenv, timezone |

---

## 🚀 Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) `^3.12.2`
- Dart SDK `^3.12.2`
- A [Supabase](https://supabase.com) project
- A [Firebase](https://console.firebase.google.com) project (with Auth enabled)
- A [OneSignal](https://onesignal.com) account (for push notifications)

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/taskly.git
cd taskly
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Configure Environment Variables

Create the credentials file at `assets/cred/.env`:

```env
SUPABASE_URL=https://your-project-id.supabase.co
SUPABASE_ANON_KEY=your-supabase-anon-key

FIREBASE_API_KEY=your-firebase-api-key
FIREBASE_PROJECT_ID=your-firebase-project-id
```

> ⚠️ **Never commit your `.env` file.** It is already listed in `.gitignore`.

### 4. Run the App

```bash
flutter run
```

---

## 📁 Project Structure

```
taskly/
├── assets/
│   ├── images/          # App icons & illustration assets
│   └── cred/            # Environment variables (.env) — gitignored
│
├── lib/
│   ├── main.dart        # App entry point & service initialization
│   │
│   ├── config/
│   │   ├── constants/   # App-wide constants & asset paths
│   │   ├── routes/      # Named route definitions
│   │   └── theme/       # Light & dark themes, colors
│   │
│   ├── data/
│   │   └── models/      # Data models (TaskModel, UserModel, LabelModel)
│   │
│   ├── presentation/
│   │   ├── providers/   # Riverpod providers (auth, task, filter, theme)
│   │   ├── screens/     # UI screens organized by feature
│   │   │   ├── auth/
│   │   │   ├── home/
│   │   │   ├── task/
│   │   │   ├── calendar/
│   │   │   ├── notification/
│   │   │   ├── profile/
│   │   │   ├── settings/
│   │   │   ├── onboarding/
│   │   │   └── splash/
│   │   └── widgets/     # Reusable UI components
│   │
│   ├── services/
│   │   ├── auth_service.dart          # Firebase + Supabase auth logic
│   │   ├── supabase_service.dart      # Supabase CRUD operations
│   │   ├── notification_service.dart  # Local & push notification setup
│   │   └── storage_service.dart       # Hive local storage
│   │
│   └── utils/
│       ├── extensions/       # Dart extension methods
│       ├── helpers/          # Utility helper functions
│       └── responsive_helper.dart  # Responsive layout utilities
│
├── android/             # Android platform config
├── ios/                 # iOS platform config
├── pubspec.yaml         # Dependencies & asset declarations
└── analysis_options.yaml
```

---

## 🔒 Environment & Security

- All secrets are loaded via `flutter_dotenv` from `assets/cred/.env`
- The `.env` file is **gitignored** and must be created locally by each developer
- Supabase Row Level Security (RLS) is recommended for production

---

## 🤝 Contributing

Contributions are welcome! Please open an issue or submit a pull request.

1. Fork the project
2. Create your feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'Add AmazingFeature'`
4. Push to the branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">
Made with ❤️ using Flutter
</div>
