# ICKIER – Furniture Retailer System

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?style=flat-square)
![Project](https://img.shields.io/badge/Project-Academic-blue?style=flat-square)

## Overview

ICKIER is a C# console-based furniture retail system developed as a Software Design Patterns (SDP) group assignment at Ngee Ann Polytechnic.

The application simulates an online furniture shopping experience, allowing customers to browse products, customise furniture, manage shopping carts, place orders and track deliveries.

The project focuses on applying object-oriented programming principles and software design patterns to common retail operations.

## Key Features

- Browse, search and filter furniture products
- Select furniture materials, including oak, pine and steel
- Customise products with warranty and installation add-ons
- Manage shopping cart items and quantities
- Checkout using different simulated payment methods
- Select standard, express or third-party delivery
- View and manage order history
- Track order and delivery status
- Repeat previous orders
- Subscribe to brand promotions and receive notifications

## Technologies Used

| Technology | Purpose |
|---|---|
| C# | Main programming language |
| .NET 9.0 | Application framework |
| Visual Studio | Development environment |

## Design Patterns Implemented

| Design Pattern | Application |
|---|---|
| State | Managing order lifecycle and status transitions |
| Strategy | Supporting different payment methods |
| Observer | Notifying subscribed customers about brand promotions |
| Decorator | Adding warranty and installation services to furniture |
| Factory Method | Creating different delivery types |
| Abstract Factory | Creating furniture products based on material families |
| Command | Repeating previous orders and supporting undo operations |
| Composite | Organising furniture catalogue components |
| Adapter | Integrating a simulated external courier service |
| Facade | Simplifying order-related operations |
| Iterator | Traversing and filtering furniture products |

## Programming Concepts

- Object-oriented programming (OOP)
- Encapsulation and inheritance
- Abstraction and polymorphism
- Interfaces and abstract classes
- Software design patterns
- Separation of responsibilities
- Collections and input validation

## Getting Started

### Prerequisites

- .NET 9.0 SDK
- Visual Studio or Visual Studio Code

### Option 1: Visual Studio

1. Clone or download the repository.
2. Open `ICKIER_Furniture_Retailer_System.slnx`.
3. Build the solution.
4. Run the application.

### Option 2: Command Line

Navigate to the project directory and run:

```bash
dotnet restore
dotnet build
dotnet run
```

## Project Scope

This application is an academic console-based simulation designed to demonstrate the practical application of software design patterns.

Payment processing and external delivery services are simulated rather than connected to live commercial services.

## Team Members

SDP Group 2

- Ada
- Rui Min
- Zi Ying
- Christina

## Acknowledgements

Developed as part of the Software Design Patterns module under the Diploma in Information Technology at Ngee Ann Polytechnic.

This project was created for educational purposes.
