<div align="center">
  <img src="screenshots/logo.png" alt="Sinema Movies Logo" width="200" />

  <h1>🎬 Sinema Movies</h1>

  <p>
    <b>A comprehensive cinema booking web application developed with Java, Jakarta EE, and Payara Micro.</b>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Java%2021-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
    <img src="https://img.shields.io/badge/Jakarta%20EE-FF9500?style=for-the-badge&logo=eclipse-foundation&logoColor=white" alt="Jakarta EE" />
    <img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white" alt="MariaDB" />
    <img src="https://img.shields.io/badge/Bootstrap-563D7C?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
  </p>
</div>

---

## 📖 About The Project

**Sinema Movies** provides a seamless movie booking experience with two dedicated interfaces:
- 👤 **Customer Portal:** Browse movies, select interactive seats, order snacks, and complete bookings.
- 🛠️ **Admin Dashboard:** Manage movie listings, schedule showtimes, track bookings, and monitor sales revenue.

*This project was originally developed as a university group project (CSC584) and has been refactored, migrated to **Java 21**, and optimized for GitHub.*

---

## ✨ Key Features

### 👤 Customer Features
- **Authentication:** Secure user registration and login.
- **Movie Browsing:** Explore **Now Showing** and **Coming Soon** catalogs.
- **Interactive Booking:** 
  - Visual cinema seat selection with booked/unavailable indicators.
  - Integrated food and beverage selection (supports multiple quantities).
- **Checkout:** Comprehensive order summary (tickets + snacks) and digital booking receipt.

### 🛠️ Admin Features
- **Secure Access:** Separate authentication for administrators.
- **Content Management:** Add, update, and delete movies and showtimes.
- **Booking Oversight:** Search, filter, and view detailed customer booking records.
- **Analytics:** View sales reports, transaction history, and revenue summaries (tickets vs. snacks).

---

## 🧰 Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Backend** | Java 21, Jakarta EE 10, Payara Micro |
| **Frontend** | HTML5, CSS3, JavaScript, Bootstrap, JSP (Server-side UI) |
| **Database** | MariaDB / MySQL, JDBC |
| **Tools** | Maven, XAMPP |

---

## 🖼️ Gallery

<details>
  <summary><b>Click to expand screenshots</b></summary>
  <br>
  
  #### Customer Views
  - **Movie Dashboard:** <br> <img src="screenshots/list.png" width="700" />
  - **Seat Selection:** <br> <img src="screenshots/seats.png" width="700" />
  - **Food & Drinks:** <br> <img src="screenshots/snacks.png" width="700" />
  - **Checkout & Payment:** <br> <img src="screenshots/payment.png" width="700" />

  #### Admin Views
  - **Manage Movies:** <br> <img src="screenshots/manage.png" width="700" />
  - **Manage Showtimes:** <br> <img src="screenshots/showtime.png" width="700" />
  - **Booking Details:** <br> <img src="screenshots/bookings.png" width="700" />
  - **Sales Report:** <br> <img src="screenshots/report.png" width="700" />
</details>

---

## 📁 Project Structure

```text
Sinema-Movies/
├── src/main/
│   ├── java/com/mycompany/sinema/
│   │   ├── controller/
│   │   ├── DAO/
│   │   ├── filter/
│   │   ├── model/
│   │   └── util/
│   ├── resources/META-INF/
│   └── webapp/
│       ├── admin/
│       ├── images/
│       ├── user/
│       └── WEB-INF/
├── database/
│   └── sinema.sql
├── screenshots/
├── pom.xml
└── README.md
