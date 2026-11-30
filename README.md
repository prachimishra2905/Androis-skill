# Androis-skill 🚀

[![Android Min SDK](https://img.shields.io/badge/Min%20SDK-24-blue.svg)](https://developer.android.com)
[![Android Target SDK](https://img.shields.io/badge/Target%20SDK-37-blue.svg)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9%2B-purple.svg)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-green.svg)](https://developer.android.com/jetpack/compose)

**Androis-skill** is a modern, production-grade Android application and architectural template. It implements official Android Architecture Guidelines, Jetpack Compose Material 3 UI, Kotlin Coroutines, and incorporates an extensive library of specialized AI Agent Skills to accelerate development and maintenance.

---

## 🌟 Key Features & Highlights

- **Modern Declarative UI:** Built entirely with Jetpack Compose and Material 3 (`androidx.compose`), following state hoisting and Unidirectional Data Flow (UDF) best practices.
- **Robust Asynchronous Concurrency:** Powered exclusively by Kotlin Coroutines and Flows for reactive, lifecycle-aware data streams.
- **Clean Architecture & Separation of Concerns:** Organized into Presentation, Domain, and Data layers leveraging the Repository pattern.
- **Comprehensive Agent Skills Integration:** Includes modular guidelines and scripts in `.github/skills/` covering architecture, performance, UI, migration, concurrency, and automated testing.

---

## 📱 Tech Stack & Specifications

| Component | Technology |
| --- | --- |
| **Minimum SDK** | API 24 (Android 7.0+) |
| **Target / Compile SDK** | API 37 |
| **Language** | Kotlin 1.9+ |
| **UI Framework** | Jetpack Compose & Material 3 |
| **State Management** | StateFlow / SharedFlow, ViewModel |
| **Build System** | Gradle (Kotlin DSL `.gradle.kts`) |
| **Testing** | JUnit, MockK, Turbine, Compose UI Test Rule |

---

## 📁 Repository Structure

```tree
P:/Androisskill/
├── app/                          # Main Android application module
│   ├── src/main/java/            # Kotlin source files, UI theme, MainActivity
│   ├── src/main/res/             # Android resources (XML values, drawables, mipmaps)
│   ├── src/test/                 # Unit tests (JUnit)
│   └── src/androidTest/          # Instrumented UI tests (Compose Testing)
├── .github/
│   └── skills/                   # Expert AI Agent Skills & Best Practices:
│       ├── architecture/         # Clean architecture, ViewModels & Data layer
│       ├── ui/                   # Compose best practices, Coil, Accessibility
│       ├── performance/          # Compose & Gradle build performance auditing
│       ├── migration/            # XML-to-Compose & RxJava-to-Coroutines guides
│       ├── concurrency_and_networking/ # Coroutines & Retrofit networking
│       └── testing_and_automation/     # Test setup & emulator automation scripts
├── Agent.md                      # Repository rules & AI agent guidelines
├── build.gradle.kts              # Root Gradle configuration
└── settings.gradle.kts           # Gradle settings
```

---

## 📐 Architecture & Data Flow

```mermaid
graph TD
    UI[Jetpack Compose UI] -->|User Actions & Events| VM[ViewModel]
    VM -->|Exposes StateFlow| UI
    VM -->|Invokes| UC[Domain UseCase / Repository]
    UC -->|Fetches Data| DS[(Data Sources: Room / Retrofit)]
```

- **Presentation Layer:** Composables observe ViewModel `StateFlow` states using Unidirectional Data Flow (UDF).
- **Domain Layer:** Optional UseCases encapsulate complex business logic.
- **Data Layer:** Repositories abstract local and remote data sources.

---

## 🧪 Testing

The project is structured for thorough test coverage:
- **Unit Tests:** Located in `app/src/test/` using JUnit.
- **UI & Instrumented Tests:** Located in `app/src/androidTest/` using `createComposeRule()`.

Run tests via Gradle:
```bash
# Run local unit tests
./gradlew test

# Run instrumented UI tests (requires connected device/emulator)
./gradlew connectedAndroidTest
```

---

## 🏁 Quick Start

1. **Open Project:** Open [Androisskill](file:///P:/Androisskill) in Android Studio (Giraffe or newer recommended).
2. **Sync Gradle:** Allow Android Studio to sync dependencies using Gradle Kotlin DSL.
3. **Build & Run:**
   - Click **Run** in Android Studio, or execute via terminal:
   ```bash
   ./gradlew assembleDebug
   ```

---

## 🤖 AI Assistant Guidelines

When interacting with AI agents on this repository, please review [Agent.md](file:///P:/Androisskill/Agent.md) for architectural preferences, preferred libraries, and rules for extending the codebase.
