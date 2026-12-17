# Solvyr AI — Complete Local Edition (Android / Termux)

Solvyr AI is an advanced AI assistant and workspace application built with Kotlin, Jetpack Compose, and OpenAI-compatible local API routing. This edition is specially configured to run seamlessly against your **Android Termux Local AI Server**.

---

## 📂 Complete Project Folder Structure

```text
solvyr-ai-local/
├── .env.example
├── .gitignore
├── build.gradle.kts
├── settings.gradle.kts
├── gradlew
├── gradle.properties
├── metadata.json
├── README.md
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/
│       └── main/
│           ├── AndroidManifest.xml
│           ├── assets/
│           │   └── solvyr_ai_.html
│           ├── java/
│           │   └── com/
│           │       └── example/
│           │           ├── MainActivity.kt
│           │           ├── data/
│           │           │   └── local/
│           │           │       ├── AppDatabase.kt
│           │           │       ├── ChatDao.kt
│           │           │       └── ChatEntities.kt
│           │           └── ui/
│           │               ├── LuminaApp.kt
│           │               ├── ChatViewModel.kt
│           │               ├── AppProjectHelper.kt
│           │               ├── ChatExportHelper.kt
│           │               ├── MediaPreviewModels.kt
│           │               ├── components/
│           │               │   ├── AssistantOrb.kt
│           │               │   ├── LiveAssistantOverlay.kt
│           │               │   ├── StudioScreens.kt
│           │               │   ├── PreviewStudioScreen.kt
│           │               │   ├── PromptLibraryDialog.kt
│           │               │   └── LuminaDialogsAndMenus.kt
│           │               └── theme/
│           │                   ├── Color.kt
│           │                   ├── Theme.kt
│           │                   └── Type.kt
│           └── res/
│               ├── drawable/
│               ├── mipmap/
│               └── values/
│                   ├── strings.xml
│                   └── colors.xml
└── server/ (Termux Local AI Server Reference)
    └── local_engine_adapter.py
```

---

## 🛠️ Local AI Engine Integration (Termux)

This project communicates directly with your local Termux AI engine using the standard OpenAI-compatible API specification. No cloud AI keys or external API dependencies are required.

### 🌐 Endpoints
- **Chat Completions:** `http://127.0.0.1:8080/v1/chat/completions`
- **Server Health Check:** `http://127.0.0.1:8080/health`

### 🤖 Supported Local Models
- `gemma-3-1b` (Gemma 3 1B)
- `qwen3-1.7b` (Qwen3 1.7B)
- `llama-3.2-3b` (Llama 3.2 3B)
- **Auto Routing:** Automatically selects the optimal local model based on task complexity.

---

## 📦 Dependencies

- **Kotlin:** 1.9+ / 2.0+
- **Jetpack Compose:** Material 3 (M3)
- **Networking:** Retrofit / Ktor / OkHttp (OpenAI JSON Payload)
- **Local Storage:** Room Database / DataStore
- **Async:** Kotlin Coroutines & Flow

---

## 🚀 Android Termux Installation & Setup Guide

### Step 1: Start Your Local AI Server in Termux
Ensure your local server is running on port `8080` and exposes the OpenAI-compatible `/v1/chat/completions` route:
```bash
# Example running llama.cpp / vLLM / local python server on Termux
python3 -m uvicorn server:app --host 127.0.0.1 --port 8080
```

### Step 2: Build & Run the Android Project
1. Clone or extract the project directory in your Android studio environment.
2. Sync Gradle dependencies.
3. Run the app on your Android device or emulator.
4. The app will automatically poll `http://127.0.0.1:8080/health` to confirm connection status with your Termux AI engine.

---

## 🔍 Troubleshooting

- **Connection Refused (`127.0.0.1:8080`):** Ensure your Termux server is bound to `127.0.0.1` and actively listening on port `8080`.
- **CORS Issues:** If running the web preview companion, ensure your Termux server allows CORS headers (`Access-Control-Allow-Origin: *`).
- **Model Not Found:** Verify that your local model manager has loaded Gemma 3 1B, Qwen3 1.7B, or Llama 3.2 3B under the exact IDs specified above.
