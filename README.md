# Easy Chain Reports

Easy Chain Reports is a web-based reporting platform that consolidates and exports data
from multiple enterprise systems such as OMS, WMS, TMS, and Masterfile.

This project is a **portfolio demonstration** inspired by real-world systems I worked on
as a Junior Software Developer.

> ⚠️ Note: All data, structures, and workflows are simplified and anonymized.

---

## 🏗 System Overview

### Integrated Systems
- **OMS** – Order management and sales transactions
- **WMS** – Inventory, receiving, and stock movement
- **TMS** – Delivery and transport reporting
- **Masterfile** – Customer, product, and warehouse reference data

### Core Features
- Centralized reporting API
- Filtered reports by date, warehouse, customer
- Export to Excel / CSV
- REST API built using .NET Minimal API
- Web interface built using ASP.NET MVC

---

## 🛠 Tech Stack
- C# / .NET 8
- ASP.NET MVC
- Minimal APIs
- SQL Server
- Dapper / EF Core (choose one)
- JavaScript / jQuery
- Git & GitHub

---

## 🔄 Architecture

Web App (MVC)
→ Calls REST API
→ Aggregates data from multiple modules
→ Returns report-ready DTOs

---

## 📊 Sample Reports
- Sales Summary Report
- Inventory Balance Report
- Receiving Report
- Delivery Performance Report

---

## 🔐 Security
- API-key based access (demo)
- Role-based filtering (Admin / User)

---

## 🚀 Purpose
This project demonstrates:
- Enterprise-style system design
- Clean API architecture
- Reporting and data aggregation logic
- Separation of concerns between UI and API
