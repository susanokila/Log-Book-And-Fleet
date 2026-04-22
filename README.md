#  Mobile Vehicle Log Book & Fleet Tracking System

##  Project Overview

A cross-platform mobile and web-based system designed to simplify **vehicle tracking, fuel monitoring, and fleet management** through an intelligent **Dual Log Book system**.

This application enables drivers and organizations to:

* Track trips and routes automatically (GPS-enabled)
* Monitor fuel usage and efficiency
* Manage multiple vehicles in one place
* Generate reports for analysis, compliance, and decision-making

---

##  Objective

To build a **robust, scalable, and eco-conscious vehicle management system** that digitizes traditional logbooks while improving efficiency, transparency, and sustainability.

---

## 🌿 Key Features

### 1. Vehicle Profile Management

* Register and manage multiple vehicles
* Store:

  * Make, Model, Year, Color
  * Plate Number & Tag (RFID/NFC)
* Upload and access:

  * Insurance documents
  * Inspection certificates
  * Permits

---

### 2. Dual Log Book System

####  Operational Tracking (Trips & Routes)

* Record:

  * Start & End odometer readings
* GPS-based route tracking (Google Maps / Mapbox)
* Categorize trips:

  * Business
  * Personal

---

####  Efficiency Tracking (Fuel & Usage)

* Log fuel entries:

  * Litres
  * Cost per litre
  * Total spend
* Automatic fuel efficiency calculation:

  * KM/L or L/100KM
* Maintenance reminders:

  * Oil changes
  * Tire rotations
  * General servicing

---

### 3.  Reporting & Analytics

* Export reports:

  * PDF
  * CSV
* Insights:

  * Fuel consumption trends
  * Mileage tracking
  * Vehicle performance

---

### 4.  Mobile Application

* Cross-platform:

  * Android
  * iOS
* Features:

  * Quick trip logging
  * Fuel entry system
  * Offline data capture (SQLite)
  * Auto-sync when online

---

### 5.  Admin Web Portal

* Fleet overview dashboard
* Real-time vehicle monitoring
* Data visualization (charts & tables)
* Report generation and export

---

### 6. 🔔 Alerts & Notifications

* Maintenance reminders
* Efficiency warnings
* System notifications

---

##  Technical Architecture

### Frontend

* Mobile App: Flutter / React Native
* Web App: React / Angular

### Backend

* Spring Boot (Java)
* RESTful APIs

### Database

* PostgreSQL / MySQL

### Storage

* Cloud storage (AWS S3 or equivalent)

### Integrations

* Google Maps / Mapbox API (GPS tracking)
* Firebase Cloud Messaging (notifications)
* RFID/NFC support

---

##  Offline Capability

* Data stored locally when offline
* Automatic synchronization when internet is available

---

##  UI/UX Design Principles

* Minimal and clean interface
* Eco-conscious design (green + soft tones)
* Fast data entry (under 5 seconds)
* Driver-friendly navigation
* Real-time feedback and alerts

---

##  Use Cases

* Logistics and delivery companies
* Taxi and ride-hailing drivers
* NGOs and field operations
* Corporate fleet management
* Individual vehicle owners

---

##  Future Enhancements

* AI-based fuel optimization insights
* Carbon emission tracking 
* Predictive maintenance alerts
* Driver behavior analytics
* Integration with IoT vehicle sensors

---

## 📁 Project Structure (Example)

```
/mobile-app
/web-portal
/backend
  ├── controllers
  ├── services
  ├── repositories
  ├── models
/database
/docs
```

---

##  Getting Started

### Prerequisites

* Node.js / Java (Spring Boot)
* Android Studio / Xcode (for mobile)
* PostgreSQL or MySQL

### Installation

```bash
# Clone repository
git clone https://github.com/your-repo/vehicle-logbook-system.git

# Navigate into project
cd vehicle-logbook-system
```

---

## 🤝 Contributing

Contributions are welcome!
Please fork the repository and submit a pull request.

---

## License

This project is licensed under the MIT License.

---

## Inspiration

Inspired by modern eco-conscious platforms and the need for **efficient, digital fleet management solutions**.

---

## 👤 Author

Developed as a full-stack system combining:

* Mobile development
* Backend engineering
* UI/UX design
* Real-world problem solving

---
