# Android All-in-One Document Reader & Editor App

## Project Goal
To build a premium offline Android All-in-One Document Reader & Editor App using Kotlin + Jetpack Compose with MVVM architecture, Room database, Hilt DI, and a full feature set covering PDF, DOCX, TXT, EPUB, code editing, file management, and more.

## Architecture Overview
The application will follow a clean architecture approach, leveraging the MVVM (Model-View-ViewModel) pattern. This will ensure a modular, testable, and maintainable codebase.

### Key Architectural Components:
- **UI Layer (View & ViewModel):** Built with Jetpack Compose for a modern and responsive user interface. ViewModels will expose UI state and handle UI-related logic.
- **Domain Layer (Use Cases/Interactors):** Contains the business logic of the application. Use cases will orchestrate data flow between the UI and data layers.
- **Data Layer (Repository & Data Sources):** Responsible for handling data operations. Repositories will abstract data sources (e.g., Room database, local files) and provide a clean API to the domain layer.

### Technologies:
- **Language:** Kotlin
- **UI Toolkit:** Jetpack Compose
- **Architecture:** MVVM, Clean Architecture
- **Dependency Injection:** Hilt
- **Database:** Room (for app settings, recent files, bookmarks)
- **Asynchronous Programming:** Kotlin Coroutines and Flow
- **File Handling:** Android's Storage Access Framework, custom file parsing libraries

## Project Structure (Initial Proposal)
```
android_document_app/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── AndroidManifest.xml
│   │   │   ├── java/com/example/documentapp/
│   │   │   │   ├── DocumentApp.kt (Application class)
│   │   │   │   ├── di/ (Hilt modules)
│   │   │   │   ├── ui/ (Compose UI, ViewModels)
│   │   │   │   ├── domain/ (Use cases, models)
│   │   │   │   ├── data/ (Repositories, data sources, Room entities)
│   │   │   │   └── utils/ (Helper classes)
│   │   │   └── res/ (Resources: layouts, drawables, values)
│   │   └── test/ (Unit tests)
│   │   └── androidTest/ (Instrumentation tests)
│   └── build.gradle.kts
├── build.gradle.kts (Project level)
├── settings.gradle.kts
└── README.md
```

## Initial Setup Steps
1. Create Android Studio project with Empty Activity template.
2. Configure `build.gradle.kts` files for Kotlin, Jetpack Compose, Hilt, Room, Coroutines.
3. Set up basic application class and Hilt entry point.
4. Define initial UI theme and navigation structure.
