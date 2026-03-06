# 🚀 NxBoost v3.0.0 — Android App

Ini adalah Android Studio project dari NxBoost Magisk Module.
WebView app yang langsung jalanin shell root via JavascriptInterface.

---

## ⚡ CARA BUILD APK

### Method 1: Android Studio (Paling Mudah)
1. Buka Android Studio
2. File → Open → pilih folder `NxBoostApp` ini
3. Tunggu Gradle sync selesai
4. Build → Build Bundle(s) / APK(s) → Build APK(s)
5. APK ada di: `app/build/outputs/apk/debug/app-debug.apk`

### Method 2: Command Line (Cepet)
```bash
cd NxBoostApp
chmod +x gradlew
./gradlew assembleDebug

# APK output:
# app/build/outputs/apk/debug/app-debug.apk
```

### Method 3: Release APK (Signed)
```bash
./gradlew assembleRelease
```

---

## 📱 REQUIREMENTS

| Item | Requirement |
|------|------------|
| Android Studio | Hedgehog+ (2023.1+) |
| Android SDK | API 26+ (Android 8.0+) |
| Java | JDK 8+ |
| HP | Harus ROOT (Magisk/KSU) |
| Module | NxBoost Magisk Module harus ter-install |

---

## 🏗️ ARSITEKTUR

```
NxBoostApp/
├── app/src/main/
│   ├── java/com/nxboost/app/
│   │   ├── MainActivity.java      ← WebView + Root Shell Bridge
│   │   └── BootReceiver.java      ← Auto-start on boot
│   ├── assets/webroot/
│   │   ├── index.html             ← UI utama NxBoost
│   │   ├── admin.html             ← Admin panel
│   │   ├── STAR.js                ← Native bridge shim
│   │   └── config.json            ← Config default
│   └── res/
│       ├── layout/activity_main.xml
│       └── values/ (strings, colors, themes)
└── build.gradle
```

---

## 🔌 CARA KERJA

1. App load `assets/webroot/index.html` via WebView
2. `STAR.js` intercept semua `exec(cmd)` calls dari HTML
3. Diterusin ke `window.NxShell.execAsync()` — Java bridge
4. Java jalanin command via `su` (root shell)
5. Hasil dikembalikan ke JavaScript via callback

---

## ⚠️ CATATAN

- HP **WAJIB ROOTED** biar semua fungsi jalan
- NxBoost Magisk module harus ter-install di `/data/adb/modules/nxboost/`
- Tanpa root, UI jalan tapi shell commands ga ada output
- Tested: MIUI 14, HyperOS 1.0, ColorOS 13, OneUI 5+

---

## 🛠️ TROUBLESHOOT

**Gradle sync gagal?**
→ File → Invalidate Caches → Restart

**Build error "SDK not found"?**
→ Local.properties harus ada `sdk.dir=/path/to/Android/sdk`

**App install gagal?**
→ Allow install dari sumber tidak dikenal di Settings

---

*NxBoost v3.0.0 — Built for performance*
