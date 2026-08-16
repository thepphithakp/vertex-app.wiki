# Welcome to the Vertex App Wiki! 🚀

Vertex is a versatile Super App designed with a modern SwiftUI architecture and domain-driven design principles. The application serves multiple completely distinct aspects of a user's life (Domains) within a single cohesive interface.

## 📖 Table of Contents

- [Getting Started](Getting-Started) - How to build and run the iOS project.
- [Architecture & Tech Stack](Architecture) - Explore the MVVM, SwiftData, and networking layers.
- [Domains & Features](Features) - Overview of the core domains (Auth, Pet, EV, Finance).
- [Pet Domain (Deep Dive)](Pet-Domain) - Details on Pet management, AI Water tracking, and caching.

## 🌟 Key Highlights

- **Modular Domain Design**: Features are highly decoupled into `AuthDomain`, `PetDomain`, `EVDomain`, etc.
- **Offline-First & Caching**: Uses `SwiftData` and memory caching (with TTL) for blazing fast, resilient performance.
- **Modern UI/UX**: Apple-like aesthetics with custom haptic feedback, fluid spring animations, and intuitive gestures (e.g., swipe-to-clear).
- **AI Integrated**: Analyzes user actions (e.g., water intake frequency) to provide real-time health and safety recommendations.
