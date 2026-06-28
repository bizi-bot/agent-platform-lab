# 🧪 Agent Platform Lab

A local-first development environment for building and experimenting with AI Agents.

This project is designed for **learning and development only** and runs entirely using the **Firebase Emulator Suite**.

No production Firebase services are required.

---

# ⚠️ Important

- ❌ Do NOT run `firebase deploy`
- ❌ Do NOT use production Firebase projects
- ✅ Everything runs locally using emulators only

---

# 🧱 Tech Stack

- React (Vite)
- Firebase Functions (Node.js)
- Firestore Emulator
- Firebase Emulator Suite

---

# 📦 Requirements

Install:

- Node.js (v18+ recommended)
- Git
- Firebase CLI

### Install Firebase CLI

```bash
npm install -g firebase-tools
```

Verify:

```bash
firebase --version
```

---

# 📥 Clone the project

```bash
git clone https://github.com/bizi-bot/agent-platform-lab.git
cd agent-platform-lab
```

---

# 📦 Install dependencies

### Root project

```bash
npm install
```

### Functions (if applicable)

```bash
cd functions
npm install
cd ..
```

---

# 🚀 Running the project

## 1. Start Firebase Emulators

```bash
npm run emulators
```

This starts:

- Firestore Emulator
- Functions Emulator

## 2. Start React frontend

In a second terminal:

```bash
npm run dev
```

Frontend will run at:

```
http://localhost:5173
```
