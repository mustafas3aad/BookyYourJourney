# BookyYourJourney ✈️🌍

 A RESTful API-based travel booking platform built with **ASP.NET Core** and **Clean Architecture** — enabling users to search hotels, book trips, leave reviews, and get real-time availability updates.

---

## 🗺️ Overview

**BookyYourJourney** is a full-featured travel booking system that provides a seamless experience for travelers to discover destinations, manage reservations, process payments, and interact with a rich admin dashboard — all powered by a robust RESTful API backend.

---

## 🏗️ Tech Stack

<p align="center">
  <img src="https://img.shields.io/badge/ASP.NET_Core_Web_API-REST_API-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/Entity_Framework_Core-ORM-6B46C1?style=flat-square&logo=.net&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL_Server-Database-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-Authentication-black?style=flat-square" />
  <img src="https://img.shields.io/badge/SignalR-RealTime-0ea5e9?style=flat-square" />
  <img src="https://img.shields.io/badge/MediatR-CQRS-7c3aed?style=flat-square" />
  <img src="https://img.shields.io/badge/Clean_Architecture-Layered_Design-9333EA?style=flat-square" />
</p>

### 🧰 Tools & Libraries

<p align="center">
  <img src="https://img.shields.io/badge/Paymob-Payment-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/AutoMapper-Mapping-10b981?style=flat-square" />
  <img src="https://img.shields.io/badge/FluentValidation-Validation-06b6d4?style=flat-square" />
  <img src="https://img.shields.io/badge/Swagger_OpenAPI-Documentation-16a34a?style=flat-square&logo=swagger&logoColor=white" />
</p>

---

## 🚀 Features

- 🔐 **User Authentication & Authorization** — JWT-based secure login and role management
- 🌍 **Destination & Hotel Search** — Browse and filter available travel destinations and hotels
- 🛫 **Trip & Booking Management** — Create, update, and cancel bookings with ease
- 💳 **Online Payment Integration** — Secure payment processing via Paymob Payment Gateway
- 📅 **Reservation History** — Full history of past and upcoming bookings per user
- ⭐ **Reviews & Ratings** — Users can leave trip reviews and rate their experience
- 🛠️ **Admin Dashboard** — Manage trips, hotels, users, and bookings from a centralized panel
- 🔔 **Real-time Availability Updates** — Live updates using SignalR
- 📄 **API Documentation** — Interactive Swagger UI for all endpoints

---

## 🧱 Architecture

The project follows **Clean Architecture** principles, separating concerns into distinct layers:

```
┌─────────────────────────────────┐
│          API Layer              │  ← Controllers, Middleware, DI
├─────────────────────────────────┤
│       Application Layer         │  ← CQRS Handlers, DTOs, Interfaces
├─────────────────────────────────┤
│         Domain Layer            │  ← Entities, Domain Logic, Enums
├─────────────────────────────────┤
│     Infrastructure Layer        │  ← External Services (Paymob, SignalR)
├─────────────────────────────────┤
│      Persistence Layer          │  ← EF Core, Repositories, Migrations
└─────────────────────────────────┘
```

---

## 📁 Project Structure

```
BookyYourJourney/
│
├── TravelBookingPortal.API/            # Entry point — controllers & config
├── TravelBookingPortal.Application/    # Business logic — CQRS, DTOs, interfaces
├── TravelBookingPortal.Domain/         # Core entities and domain models
├── TravelBookingPortal.Infrastructure/ # External integrations (payments, SignalR)
├── TravelBookingPortal.Persistence/    # EF Core DbContext, repositories, migrations
│
├── Travel Booking Portal.sln           # Visual Studio solution file
├── .gitignore
└── README.md
```


## 📖 API Documentation

Once the application is running, full interactive API documentation is available at:

```
https://localhost:{port}/swagger/index.html
```

Key endpoint groups:
- `/api/auth` — Register, Login, Refresh Token
- `/api/destinations` — Browse and search destinations
- `/api/hotels` — Hotel search and details
- `/api/bookings` — Create and manage bookings
- `/api/payments` — Payment processing
- `/api/reviews` — Submit and view reviews
- `/api/admin` — Admin management panel
