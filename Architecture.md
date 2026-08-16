# Architecture & Tech Stack 🏗️

Vertex App uses a modern iOS tech stack focused on scalability, performance, and developer experience.

## Tech Stack
- **UI Framework:** SwiftUI
- **Architecture Pattern:** MVVM (Model-View-ViewModel) with Domain-Driven Design (DDD)
- **Local Database:** SwiftData
- **Networking:** Custom `NetworkManager` via `URLSession` with async/await
- **Concurrency:** Swift Structured Concurrency (`async/await`, `Task`, `@MainActor`)

## Domain-Driven Design (DDD)
To keep the Super App maintainable, code is split into **Domains**. Each domain encapsulates its own Models, Views, ViewModels, and Repositories.

- `AuthDomain`: Handles Login, Signup, and JWT Token management.
- `PetDomain`: Handles everything related to pets (Cats, Water Tracker, Litter, Booking).
- `EVDomain`: Handles EV tracking and smart parking memory.
- `ProfileDomain`: User settings and security.

## Data Flow & State Management
- **AppStore**: Global `@EnvironmentObject` containing cross-domain state (e.g., User info, Authentication status).
- **Domain Stores (e.g., PetStore)**: Shared state *within* a specific domain to prevent prop-drilling and allow instantaneous local caching.
- **ViewModels**: Used for handling business logic specific to a single View (e.g., `PetListViewModel`).

## Networking & Security
- **NetworkManager**: A centralized singleton that injects JWT tokens, handles Distributed Tracing headers (`X-Request-Id`, `X-Source-System`), and parses errors.
- **Global Error Handling**: Uncaught API errors bubble up to `GlobalErrorManager` which displays intuitive alerts with Request IDs to the user.
- **Environment Config**: Controlled via `AppConfig.swift` (Development, Staging, Production environments).
