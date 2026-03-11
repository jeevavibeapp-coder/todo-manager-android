# ✅ TaskFlow — Android To-Do Manager

> A beautiful, offline-first Android to-do app built with HTML/WebView + n8n webhook sync.
> Designed in Figma · Built for Android · Powered by n8n automation.

![Android](https://img.shields.io/badge/Android-26%2B-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk)
![n8n](https://img.shields.io/badge/n8n-Webhook%20Sync-EA4B71?logo=n8n)
![Build](https://github.com/jeevavibeapp-coder/todo-manager-android/actions/workflows/build.yml/badge.svg)

---

## 📱 Features

| Feature | Details |
|---|---|
| ✅ Add / complete / delete tasks | Full CRUD with smooth animations |
| 🏷️ Task categories | Work · Personal · Health · Other |
| 📊 Progress tracker | Real-time daily progress bar |
| 🔍 Filter tasks | All · Pending · Done · by Category |
| 🔄 n8n Sync | Webhook push on every task action |
| 💾 Offline storage | localStorage — works without internet |
| 🌑 Dark mode | Ink-on-paper aesthetic, edge-to-edge |

---

## 🏗️ Architecture

```
todo-manager-android/
├── app/src/main/
│   ├── assets/index.html          ← Full app UI (HTML/CSS/JS)
│   ├── java/.../MainActivity.java ← WebView host
│   └── res/                       ← Android resources
├── n8n/
│   └── taskflow-webhook-workflow.json  ← Import into n8n
├── .github/workflows/build.yml    ← GitHub Actions APK build
└── figma/
    └── design-link.md             ← Figma design file reference
```

---

## 🔄 n8n Integration

The app syncs tasks to your n8n instance via webhook.

### Setup
1. Open your n8n instance
2. Import `n8n/taskflow-webhook-workflow.json`
3. Activate the workflow
4. Copy your webhook URL
5. Update `N8N_WEBHOOK` constant in `assets/index.html`:
```js
const N8N_WEBHOOK = 'https://your-n8n-instance.com/webhook/taskflow-todo';
```

### Webhook Payload
```json
{
  "action": "add | update | delete | sync",
  "task": {
    "id": "task_1234567890",
    "title": "Build the app",
    "tag": "work",
    "done": false,
    "time": "09:30 AM",
    "created": "2026-03-11T04:00:00.000Z"
  },
  "timestamp": "2026-03-11T04:00:00.000Z"
}
```

---

## 🎨 Figma Design

The UI was designed in Figma with a **dark ink-on-paper** aesthetic.

- **Color Palette**: `#0e0e0e` base · `#f0a500` amber accent · `#e06c4a` warm orange
- **Typography**: Playfair Display (headings) + DM Sans (body)
- **Components**: TaskCard · FilterPill · FAB · BottomSheet Modal

📐 [Open Figma Design File →](./figma/design-link.md)

---

## 🚀 Build & Run

### Requirements
- Android Studio Hedgehog+
- JDK 17
- Android SDK 34

### Steps
```bash
git clone https://github.com/jeevavibeapp-coder/todo-manager-android.git
cd todo-manager-android
./gradlew assembleDebug
# APK → app/build/outputs/apk/debug/
```

### GitHub Actions
Every push to `main` automatically builds both Debug and Release APKs.
Download from the **Actions** tab → latest run → Artifacts.

---

## 📊 Tech Stack

| Layer | Technology |
|---|---|
| Android wrapper | Java + WebView |
| App UI | HTML5 + CSS3 + Vanilla JS |
| Fonts | Google Fonts (Playfair Display, DM Sans) |
| Storage | localStorage (offline-first) |
| Backend sync | n8n webhook |
| Design | Figma |
| CI/CD | GitHub Actions |

---

## 👤 Author

**Jeeva** · [@jeevavibeapp-coder](https://github.com/jeevavibeapp-coder)  
Data Engineer · Chennai, India

---

## 📄 License

MIT License — free to use and modify.
