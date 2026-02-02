# PhenoHunt App (Showcase) 🧬

> **Scientific Decision Support System - Android Native**

**PhenoHunt** is a specialized tool designed for field scientists (agronomists and phenotypers) who need to make complex selection decisions in offline environments. It embeds the **ParaSense Neuro-Symbolic Engine** directly on the device (Edge AI).

[![Get it on Google Play](https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png)](https://play.google.com/store/apps/details?id=com.phenohunt)

## Key Features

- **🛡️ 100% Offline-First:** Built with SQLite and localized data sync. Zero dependency on cloud connectivity for core decision logic.
- **🧠 Embedded Logic Engine:** Runs Paraconsistent Analysis locally on the JVM (Android), allowing for complex multi-criteria decision making in milliseconds.
- **⚡ Android Native:** Written in Java/Kotlin for maximum performance and hardware integration.

## Technical Highlights

### Architecture
The app follows a rigid **MVVM (Model-View-ViewModel)** architecture with **Repository Pattern** for data abstraction.

- **Data Layer:** Room Database (SQLite) + Retrofit (Sync).
- **Domain Layer:** ParaSense Core Integration (Pure Java Logic).
- **UI Layer:** Native Views / Material Design.

### The Challenge: Subjective Data in the Field
Scientists often disagree on the quality of a specimen.
- Scientist A rates "Vigor" as 8/10.
- Scientist B rates "Vigor" as 4/10.
- Environmental data suggests drought stress.

PhenoHunt aggregates these inputs into a **Unified Decision Lattice**, highlighting the conflict for the lead researcher instead of just averaging the numbers (which would hide the anomaly).

## Gallery

*(Screenshots placeholder - To be added)*
- `Dashboard View`: Overview of field trials.
- `Decision Lattice`: Visualizing the trade-off.
- `Sync Mechanism`: Conflict resolution screen.

---
*Developed by [Pedro Merino](https://github.com/pedromerino)*
