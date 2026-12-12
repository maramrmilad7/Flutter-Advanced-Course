

## 📖 About This Project (Clean Architecture & CI/CD)
This repository represents an advanced learning journey in Flutter development. It implements best practices in software architecture, state management, and CI/CD automation. It was built as part of the "Flutter Advanced" course.

## 🛠️ Tech Stack & Libraries Used

### 1. Architecture & State Management
*   **Clean Architecture**: Separation of concerns (Data, Domain, Presentation).
*   **Flutter Bloc / Cubit**: For clean and testable state management.
*   **Freezed & Json Serializable**: For automatic generation of Models and States.
*   **GetIt**: For Dependency Injection.

### 2. Networking & Data
*   **Dio & Retrofit**: For efficient API requests.
*   **Shared Preferences & Secure Storage**: For secure user data and token storage.

### 3. UI
*   **ScreenUtil**: For responsive UI.
*   **Flutter SVG**: For vector graphics.
*   **Shimmer**: For loading effects.

### 4. CI/CD & DevOps
*   **Environment Flavors**: Separate `Production` and `Development` environments.
*   **Fastlane**: Automating build and upload to Firebase App Distribution.
*   **GitHub Actions**: Automated workflows on code push.
*   **Firebase App Distribution**: Distributing builds to testers.

---

## ⚙️ Troubleshooting & Learnings
*   **Android Versions**: Upgraded AGP and Gradle to match Flutter requirements.
*   **Fastlane & Ruby**: Resolved permission and native extension issues on Linux.
*   **Git Management**: Used `.gitignore` correctly to exclude heavy folders (`vendor`, `build`) to avoid HTTP 408 errors.
*   **Network Issues**: Used OpenVPN to bypass connection issues with Google servers during large file uploads.

---

## ⏸️ Project Status

**Current Status: Paused**

All course lessons regarding Clean Architecture, State Management, and CI/CD have been completed. 
**Next Step:** Paused the course to start building a **real-world project from scratch** to apply these concepts practically.

### 📌 How to resume:
*   The current code is saved on branch: `feature/flavors`.
*   For CI/CD reference: Check `Fastfile` and `.github/workflows/main.yml`.

---
*Documented as a personal technical reference and learning milestone.*
