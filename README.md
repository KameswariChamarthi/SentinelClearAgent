# 🛡️ Sentinel
### Offline AI-Powered Windows System Maintenance Agent

> **Sentinel** is an offline, AI-powered Windows system maintenance agent that intelligently identifies safe cleanup opportunities while ensuring **nothing is ever deleted without explicit user approval.**

---

## ✨ Features

- 🔒 Fully Offline – No cloud APIs, telemetry, or internet connection required
- 🤖 AI-Inspired Agent Workflow
- 💾 Intelligent Disk Monitoring
- 🧹 Safe Cleanup Recommendations
- ✅ Explicit User Approval Before Every Cleanup
- 🛡️ Default-Deny Security Model
- 📊 Storage Analytics & Health Score
- 💡 SQLite-Based Learning Preferences
- 📝 Structured Logging & Reports
- 🎨 Modern PySide6 Desktop GUI
- 🧩 Modular & Extensible Architecture
- ✅ 24 Passing Unit & Integration Tests

---

## 🧠 Agent Workflow

```
Observe
    ↓
Analyze
    ↓
Reason
    ↓
Ask Permission
    ↓
Execute
    ↓
Verify
    ↓
Log
    ↓
Sleep
```

Every cleanup request follows this workflow before any files are removed.

---

## 🛡️ Security First

Sentinel follows a **Defense-in-Depth** security model.

### ✔ Default-Deny Policy
Anything not explicitly recognized as a safe cleanup target is treated as protected.

### ✔ User Approval Required
No files are deleted automatically.

Every cleanup operation requires explicit approval from the user.

### ✔ Independent Verification
Even after approval, every file is checked again before deletion.

Protected locations include:

- Documents
- Desktop
- Pictures
- Videos
- Program Files
- Program Files (x86)
- Windows
- System32
- Registry
- `.git`
- `.ssh`
- OneDrive

---

## 📂 Supported Cleanup Targets

Currently supported:

- Windows Temp
- User Temp
- Recycle Bin
- Browser Cache
- Thumbnail Cache
- Crash Dumps
- Windows Update Leftovers
- Delivery Optimization Cache
- Prefetch
- pip Cache
- npm Cache
- Gradle Cache
- Maven Cache
- VS Code Cache
- Old Downloads
- ZIP Files
- ISO Files
- Unused `node_modules`
- Unused Python Virtual Environments

---

## 🏗️ Architecture

```
sentinel/
│
├── agents/
├── core/
├── gui/
├── models/
├── services/
├── utils/
├── config/
├── logs/
├── tests/
│
├── main.py
├── requirements.txt
└── sentinel.spec
```

---

## ⚙️ Tech Stack

| Component | Technology |
|----------|------------|
| Language | Python 3.12 |
| GUI | PySide6 |
| Database | SQLite |
| Testing | PyTest |
| Packaging | PyInstaller |

---

## 🚀 Getting Started

```bash
git clone https://github.com/KameswariChamarthi/SentinelClearAgent.git

cd SentinelClearAgent

python -m venv .venv

.venv\Scripts\activate

pip install -r requirements.txt

python main.py
```

---

## 🧪 Running Tests

```bash
pytest tests -v
```

**Current Status**

- ✅ 24 Tests Passing

---

## 📦 Build Executable

```bash
pyinstaller sentinel.spec
```

The executable will be available inside:

```
dist/Sentinel/
```

---

## 📈 Roadmap

### Completed

- ✅ Offline Cleanup Agent
- ✅ Disk Monitoring
- ✅ Permission Workflow
- ✅ SQLite Preferences
- ✅ Dashboard
- ✅ Reports
- ✅ Logging
- ✅ 18 Cleanup Scanners

### Coming Soon

- Docker Cleanup
- Conda Environment Cleanup
- Unity Cache Cleanup
- Unreal Engine Cache Cleanup
- Visual Studio Cleanup
- Android Studio Cleanup
- Duplicate File Detection
- Duplicate Photo Detection
- RAM Optimization Agent
- CPU Health Agent
- Battery Health Agent
- Security Agent

---

## 🤝 Contributing

Contributions, feature requests, and bug reports are always welcome.

If you'd like to improve Sentinel, feel free to fork the repository and submit a pull request.

---

## 📜 License

This project is licensed under the MIT License.

---

⭐ If you found this project interesting, consider giving it a star!
