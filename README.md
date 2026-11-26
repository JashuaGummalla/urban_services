# 🏙️ Urban Service Booking Platform

> A full-stack web application that connects customers with local service providers such as plumbers, cleaners, electricians, and other service professionals.

The **Urban Service Booking Platform** provides a complete workflow for discovering services, creating bookings, matching customers with relevant service providers, managing jobs, and coordinating service fulfillment.

---

## ✨ Key Features

### 👤 Customer Module

- 🔐 Secure registration and login
- 🔎 Search services by keyword
- 🏷️ Filter services by category
- 📋 View detailed service information
- 💰 View service pricing
- ⏱️ View estimated service duration
- 📅 Select booking date and time
- 📍 Use current location to auto-fill coordinates
- 🏠 Manage booking addresses
- 📊 View booking history
- 🔄 Track booking status
- ❌ Cancel pending bookings

---

### 🧑‍🔧 Service Provider Module

- 📝 Specialized provider registration
- 🛠️ Add skills and experience
- 👤 Manage provider profile
- 🖼️ Upload and manage profile picture
- 🔧 Select services offered
- 📥 Receive relevant job requests
- 🧠 Smart job matching based on offered services
- ✅ Accept job requests
- 🔄 Confirm and complete jobs
- 📍 Navigate to customer locations using Google Maps
- 🔒 Customer contact information is revealed only after booking confirmation

---

### 🛡️ Admin Module

- 📊 Administrative dashboard
- 💰 View revenue statistics
- 📅 Monitor active bookings
- 👥 Monitor new service providers
- ✅ Verify service providers
- 🛠️ Manage services
- 🏷️ Manage service categories
- 📋 Oversee system-wide bookings

---

# 🔄 How It Works

## 1️⃣ Customer Booking Journey

```text
Customer
   │
   ▼
Search for Service
   │
   ▼
Select Service
   │
   ▼
View Service Details
   │
   ▼
Choose Date & Time
   │
   ▼
Use Current Location
   │
   ▼
Submit Booking
   │
   ▼
Pending Booking
```

### Example

A customer searches for **"Plumber"**, selects a service, views its details, chooses a suitable date and time, uses their current location, and submits the booking.

The booking is then created with a **Pending** status.

---

## 2️⃣ Service Fulfillment Workflow

```text
New Booking
     │
     ▼
Relevant Providers
Receive Job Request
     │
     ▼
Provider Accepts Job
     │
     ▼
Booking Confirmed
     │
     ▼
Customer Details Revealed
     │
     ▼
Google Maps Navigation
     │
     ▼
Service Completed
```

This workflow connects customers with providers while controlling when customer contact information becomes available.

---

# 🧠 Smart Job Matching

One of the core features of the platform is **service-based job matching**.

When a customer creates a booking, the backend identifies service providers who offer the selected service.

```text
Customer selects service
        ↓
Booking created
        ↓
Backend checks requested service
        ↓
Matching providers identified
        ↓
Providers receive job request
```

This prevents unrelated service providers from receiving irrelevant job requests.

---

# 📍 Geolocation & Maps

The platform includes browser-based geolocation functionality.

### Customer

The **Use My Location** feature can automatically obtain the customer's location and populate the required map coordinates.

### Service Provider

After accepting a job, the provider can use **Google Maps** navigation to reach the customer's location.

```text
Customer Location
       ↓
Booking
       ↓
Provider accepts
       ↓
Google Maps
       ↓
Customer Location
```

---

# 🔐 Privacy & Security

The platform includes role-based workflows and controlled access to customer information.

A key privacy feature is:

> **Service providers only receive customer contact details after confirming the booking.**

This helps prevent unnecessary exposure of customer information before a provider accepts the job.

---

# ⏰ Booking Validation

The booking system includes client-side validation using JavaScript.

The application validates:

- 📅 Past dates
- 🕘 Booking time
- ⏰ Business-hour restrictions

Invalid dates and times are prevented before the booking is submitted.

---

# 🎨 UI / UX

The application focuses on a modern and responsive interface.

### Design Features

- ✨ Glassmorphism navigation bar
- 📌 Sticky filtering sidebar
- 📱 Responsive layouts
- 🗂️ Responsive service grids
- 🖱️ Hover animations
- 🎯 Interactive service cards
- 📍 Location-based interaction

The interface is designed to work across different screen sizes while keeping the booking workflow straightforward.

---

# 🛠️ Tech Stack

### Backend

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white"/>
</p>

### Frontend

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
</p>

### Database

<p>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
</p>

### Integrations

- 📍 Browser Geolocation API
- 🗺️ Google Maps integration

---

# 📂 Project Structure

```text
urban_services/
│
├── accounts/
│   └── User authentication & account functionality
│
├── bookings/
│   └── Booking management functionality
│
├── services/
│   └── Service and category functionality
│
├── user_portal/
│   └── User-facing portal functionality
│
├── templates/
│   └── HTML templates
│
├── static/
│   └── CSS, JavaScript and static assets
│
├── urban_services/
│   └── Django project configuration
│
├── manage.py
│
├── Procfile
├── build.sh
├── DEPLOYMENT.md
└── project_features.md
```

---

# 🚀 Core Application Flow

The platform brings together three major roles:

```text
                 ┌─────────────────────┐
                 │      CUSTOMER       │
                 │                     │
                 │ Search Services     │
                 │ Create Booking     │
                 │ Track Booking      │
                 └──────────┬──────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │    BOOKING    │
                    │    SYSTEM     │
                    └───────┬───────┘
                            │
                            ▼
                 ┌─────────────────────┐
                 │  SERVICE PROVIDER   │
                 │                     │
                 │ Receive Job         │
                 │ Accept              │
                 │ Confirm             │
                 │ Complete            │
                 └──────────┬──────────┘
                            │
                            ▼
                     Google Maps
                       Navigation


                 ┌─────────────────────┐
                 │       ADMIN         │
                 │                     │
                 │ Providers           │
                 │ Services            │
                 │ Categories          │
                 │ Bookings            │
                 │ Statistics          │
                 └─────────────────────┘
```

---

# 💡 What This Project Demonstrates

This project demonstrates practical experience with:

- Full-stack web application development
- Django application architecture
- User authentication and role-based workflows
- Database-backed booking systems
- Service discovery and filtering
- Backend business logic
- Provider-service matching
- Browser geolocation
- Google Maps integration
- Client-side validation
- Responsive UI design
- Administrative dashboards
- Privacy-aware information handling
- Deployment configuration

---

## 👨‍💻 Developer

**Jashua Gummalla**

🚀 Full-Stack Developer • 🐍 Python & Django • ⚡ JavaScript

🌐 Building practical, responsive web applications with a focus on real-world problem solving.

---

---

<p align="center">

## 🏙️ Urban Services

**Connecting customers with local service providers.**

Built with 🐍 Python • Django • JavaScript • HTML • CSS

</p>
