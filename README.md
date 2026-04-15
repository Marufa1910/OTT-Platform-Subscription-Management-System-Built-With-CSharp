# OTT Platform Subscription Management System 📺

A professional C# Console Application engineered with **Clean Architecture** and **Design Patterns** to manage subscription lifecycles and business analytics.

## 🚀 Overview
This system provides a robust solution for managing an OTT platform’s user base. It goes beyond simple CRUD (Create, Read, Update, Delete) operations by implementing a dedicated logic layer for financial reporting and automated subscription lifecycle management.

## 🏗️ Architecture & Design Patterns
The project follows **N-Tier Architecture** and **Interface-Driven Development** to ensure high cohesion and low coupling:

* **Factory Pattern:** (`BaseSubscriptionFactory`) Handles the complex creation logic for different subscription tiers (Free Trial, Monthly, Yearly) without cluttering the main logic.
* **Repository Pattern:** (`IUserRepo`) Abstracted data access layer to ensure the system is independent of the data source.
* **Manager Layer:** Specialized managers (e.g., `RevenueManager`, `UserManager`) handle the core business rules and calculations.
* **Interface-Driven:** Uses `IUserManager` and `IUserRepo` to ensure the system is modular, scalable, and unit-testable.

## 💡 Key Features
* **Revenue Intelligence:** A dedicated **`RevenueManager`** that calculates:
    * **Gross Platform Revenue:** Total historical value.
    * **Active Revenue:** Current value from active subscriptions only.
* **Automated Lifecycle Management:** Logic to automatically determine `Active` vs. `Expired` status based on payment dates and subscription types.
* **Business Insight Dashboard:** A high-readability terminal UI featuring ASCII-formatted tables and real-time financial performance reports.
* **Subscription Logic:** Automated calculation of costs, discounts, and expiry dates (7-day, 30-day, and 365-day intervals).

## 📁 Project Structure
```text
FinalProjectOTTPlatform/
├── Entities/       # Domain Models (User.cs)
├── Enums/          # Strong typing (SubscriptionType, UserType)
├── Factory/        # Factory Pattern implementation for Subscriptions
├── Interfaces/     # IUserManager, IUserRepo for abstraction
├── Manager/        # Business Logic & RevenueManager
├── Repositories/   # Data Access Logic
└── Program.cs      # Console UI & Main Entry Point
```

## 🛠️ Tech Stack
* **Language:** C#
* **Platform:** .NET Console
* **Logic:**  Interface-driven design, Factory & Repository patterns.

## 👩‍💻 Developed By
**Marufa Monjuri** | Dhaka, Bangladesh* | 2026*

---

## 🎵 Credits
* **Mentorship:** Special thanks to **Nishat Sharmeen Mam** for professional guidance.
* **Music:** *Cheer Up!* by Keys of Moon | [SoundCloud](https://soundcloud.com/keysofmoon)
    * Licensed under CC BY 4.0 via [Chosic](https://www.chosic.com/free-music/all/)

---

### How to Run
1. Clone the repository.
2. Open the `.sln` file in Visual Studio.
3. Press `F5` to run the console application.
