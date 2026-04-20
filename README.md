# 🏛️ OBBS — Online Banquet Booking System

A web-based application to manage banquet hall reservations, customer data, and event bookings — built with PHP and MySQL.

---

## 📌 About the Project

The **Online Banquet Booking System (OBBS)** is a full-stack web application designed to replace manual, spreadsheet-based booking processes at banquet halls. It provides a centralized platform where customers can search for and book banquet halls online, while administrators can manage all bookings, services, and customer data from a single dashboard.

This project was developed as part of a BCA final year project (2023).

---

## 🚀 Features

### Customer Side
- Register and log in to a personal account
- Browse available banquet halls and services
- Book a venue for weddings, events, and functions
- View booking history and status

### Admin Side
- Secure admin login and dashboard
- View, manage, and update all customer bookings
- Search bookings by name or mobile number
- Generate date-range reports for bookings
- Manage services, event types, and pages
- Track and respond to customer contact queries

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | PHP, HTML, CSS |
| Backend | PHP (HyperText Preprocessor) |
| Database | MySQL |
| Local Server | XAMPP |
| Browser Support | Chrome, Edge, Firefox, Opera |

---

## 🗄️ Database Design

The system uses a relational MySQL database with the following key tables:

- **tbluser** — stores customer registration details (name, mobile, email, password)
- **tblservice** — manages banquet services and pricing
- **tbleventtype** — stores different event categories
- **tblpage** — manages website content pages
- **tblcontact** — stores customer contact/query submissions
- **Booking table** — links customers to their booked events with timestamps

---

## 📊 System Design

The project includes full system documentation:
- ✅ E-R Diagram
- ✅ Data Flow Diagram (DFD)
- ✅ Component Diagram (Login → Booking → Book Order → Customer)
- ✅ State Chart Diagram (Manager Login → Customer Places Order → Manager Handles → Bill Generated → Customer Gets Bill)
- ✅ Data Dictionary with all table schemas

---

## 📷 Screenshots

### Home Page
![OBBS Home Page](screenshots/home.png)

### Admin Dashboard
![Admin Dashboard](screenshots/admin-dashboard.png)

### Booking Search
![Booking Search](screenshots/booking-search.png)

### Between Dates Report
![Report](screenshots/report.png)

---

## ⚙️ How to Run Locally

1. **Install XAMPP** from [https://www.apachefriends.org](https://www.apachefriends.org)
2. **Clone or download** this repository into your `htdocs` folder:
   ```
   C:/xampp/htdocs/banquet/
   ```
3. **Import the database:**
   - Open `phpMyAdmin` at `http://localhost/phpmyadmin`
   - Create a new database named `banquet`
   - Import the provided `.sql` file
4. **Run the project:**
   - Start Apache and MySQL in XAMPP Control Panel
   - Open browser and go to `http://localhost/banquet/`

---

## 💡 Problem Solved

**Before this system**, banquet halls relied on spreadsheets and phone calls to manage bookings — which caused:
- Data loss and manual errors
- Difficulty tracking cancellations
- No way to generate reports
- Slow retrieval of customer information

**This system** eliminates these issues by providing a fully digital, centralized booking and management platform.

---

## 🔮 Future Enhancements

- Online payment gateway integration
- Email/SMS confirmation to customers
- Mobile app version
- Analytics dashboard for booking trends

---

## 👩‍💻 Developer

**Masrura Khan**  
BCA Graduate | Aspiring Data Analyst  
📍 Pune, India  
🔗 [GitHub Profile](https://github.com/Masrura-Khan)

---

## 📄 License

This project was developed for academic purposes.

