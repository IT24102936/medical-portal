# 🏥 Medisphere — Web-Based Medical Portal

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.4-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Maven](https://img.shields.io/badge/Maven-WAR-C71A36?logo=apachemaven&logoColor=white)](https://maven.apache.org/)

Welcome to **Medisphere**, a centralized, full-stack **Web-Based Medical Portal** developed for the **Software Engineering (SE2030)** module at the **Faculty of Computing, Sri Lanka Institute of Information Technology (SLIIT)** (Year 2 Semester 1, 2025 — **Group `2025-Y2-S1-MLB-B11G1-06` | `PGNO-206`**).

Built with **Java 21**, **Spring Boot 3.3.4**, **Spring Data JPA**, and **MySQL**, Medisphere digitizes core hospital workflows—connecting **Patients, Doctors, Receptionists, Pharmacists, Lab Technicians, Finance Managers, and System Administrators** on a single role-based web platform to replace fragmented manual processes across appointments, prescriptions, laboratory reporting, pharmacy inventory, and billing.

---

## ✨ Key Features

- **🔐 Authentication & Role-Based Access Control (RBAC):**
  - Cryptographic password hashing using **Spring Security Crypto** (`password_hash`).
  - Session-managed authentication with dedicated dashboards and access boundaries across **7 user roles** (`Admin`, `Doctor`, `Patient`, `Receptionist`, `Pharmacist`, `Lab Technician`, `Finance Manager`).
- **🛡️ System Administration & Reporting:**
  - Executive admin dashboard displaying total patients, active doctors, daily appointments, specialization breakdowns, and appointment trend analytics.
  - Full account lifecycle management for patients, doctors, and hospital staff (add, edit, delete, and enable/disable accounts).
  - Custom date-range operational report generation for appointments and billing with Excel export support via **Apache POI**.
- **🩺 Doctor & Profile Management:**
  - Secure registration, authentication, and specialization profile management.
  - Daily and 7-day upcoming appointment schedules.
  - Digital prescription creation and lab test order issuance linked directly to patient records.
- **👤 Patient Portal:**
  - Self-service registration, login, and personal profile management.
  - Guided 4-step online appointment booking wizard (Select Doctor → Choose Date → Select Time Slot → Confirm).
  - Centralized access to personal prescriptions, medical/lab reports, and billing history.
- **📅 Appointment Scheduling & Management (Receptionist):**
  - Dedicated receptionist dashboard for counter bookings, rescheduling, and cancellations.
  - Real-time doctor availability slot checker with `@Transactional` double-booking prevention.
  - Multi-filter appointment search by patient, doctor, status, and date range.
- **💊 Pharmacy & Laboratory Services:**
  - **Pharmacist Portal:** Manage doctor-issued prescriptions, monitor medication stock levels and expiry dates, record dispensing/damage reductions, restock inventory, and track low-stock alerts.
  - **Lab Technician Portal:** Receive and accept doctor-issued lab test orders and attach shareable digital medical report links directly to patient profiles.
- **💳 Billing & Invoice Management (Finance Manager):**
  - Create patient invoices, track total and pending revenue, and update payment statuses (`PENDING` / `PAID`).
  - Accurate financial handling using `BigDecimal` and `@Transactional` concurrency control.
  - Simulated patient checkout supporting Credit/Debit Card, Bank Transfer, and Counter Cash flows.

---

## 🎨 Architecture & Design

Medisphere follows a layered **Model-View-Controller (MVC)** architecture incorporating standard enterprise design patterns:

- **Repository Pattern:** Data access is abstracted through Spring Data `JpaRepository` interfaces using parameterized `@Query` bindings to mitigate SQL injection.
- **Facade Pattern:** Service classes (such as `PharmacistServices`) encapsulate complex multi-repository workflows behind clean business-logic interfaces.
- **Singleton Pattern:** Controllers, services, and repositories are managed as Spring singleton beans within the application context.
- **Normalized Relational Database (MySQL):**
  - **Users & Roles:** `Employee` (specialized into `Admin`, `Doctor`, `Receptionist`, `Lab_Technician`, `Pharmacist`, `Finance_Admin`), `Patient`, `employee_phone`, `patient_phone`.
  - **Clinical Operations:** `Appointment`, `Doctor_Patient_Checkup`, `Prescription`, `Prescription_Medicine`, `Lab_Order`, `Medical_Report`.
  - **Pharmacy & Finance:** `Medicine`, `Medicine_Inventory`, `Bill`, `Finance_Report`.

---

## 🛠️ Technologies & Tools

| Layer | Technologies |
| :--- | :--- |
| **Core Language** | Java 21 |
| **Backend Framework** | Spring Boot 3.3.4 (Spring MVC, Spring Data JPA, Hibernate) |
| **Security** | Spring Security Crypto 6.3.3, HTTP Session Management, RBAC |
| **Frontend & Views** | JSP, JSTL 3.0 (`jakarta.servlet.jsp.jstl`), Bootstrap 5, HTML5, CSS3, JavaScript |
| **Database** | MySQL 8.0+, MySQL Connector/J |
| **Reporting & Utilities** | Apache POI 5.2.3 (`poi`, `poi-ooxml`), Project Lombok 1.18.34 |
| **Build & Deployment** | Apache Maven (`maven-war-plugin` 3.4.0), Jakarta Servlet API 6.0, Apache Tomcat |
| **Development & VCS** | IntelliJ IDEA / Eclipse, Git & GitHub |

---

## 🚀 Getting Started

### Prerequisites

Ensure the following tools are installed on your machine:

- **Java Development Kit (JDK) 21** or higher
- **Apache Maven 3.8+**
- **MySQL Server 8.0+**
- **Git**

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/IT24102936/medical-portal.git](https://github.com/IT24102936/medical-portal.git)
   cd medical-portal
   ```

2. **Create the MySQL database:**
   ```sql
   CREATE DATABASE medisphere_db;
   ```

3. **Configure application properties:**
   Update `src/main/resources/application.properties` with your local MySQL connection details:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/medisphere_db
   spring.datasource.username=your_mysql_username
   spring.datasource.password=your_mysql_password
   spring.jpa.hibernate.ddl-auto=update
   spring.mvc.view.prefix=/WEB-INF/jsp/
   spring.mvc.view.suffix=.jsp
   ```

4. **Build the project with Maven:**
   ```bash
   mvn clean install
   ```

### 🏃 Running the Application

- **Option 1: Run with the Spring Boot Maven Plugin (Recommended)**
  ```bash
  mvn spring-boot:run
  ```
  Access the portal at: `http://localhost:8080`

- **Option 2: Deploy WAR to a Standalone Apache Tomcat Server**
  1. Locate the packaged WAR file at `target/medical-portal.war`.
  2. Copy `medical-portal.war` into your Apache Tomcat `webapps/` directory.
  3. Start Tomcat and navigate to `http://localhost:8080/medical-portal`.

---

## 📖 How to Use

1. Open your web browser and go to `http://localhost:8080`.
2. **Patients:** Register an account or sign in to book appointments through the 4-step booking wizard, update profile information, and view prescriptions, lab reports, and invoices.
3. **Doctors:** Sign in to inspect daily and 7-day upcoming schedules, manage specialization details, and issue digital prescriptions or lab orders.
4. **Receptionists:** Check available doctor time slots and book, reschedule, or cancel counter appointments with built-in conflict prevention.
5. **Pharmacists:** Review doctor-issued prescriptions, dispense medicines, record stock reductions (dispensed/damaged/expired), and restock inventory.
6. **Lab Technicians:** Accept incoming doctor test orders and attach digital lab report links to patient profiles.
7. **Finance Managers:** Generate invoices, review total vs. pending revenue, and mark bills as `PAID` or `PENDING`.
8. **System Administrators:** Monitor hospital analytics from the executive dashboard, manage all user accounts (create, edit, disable/enable, delete), and generate date-range reports.

---

## 🏛️ Project File Structure

```bash
medical-portal/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/medicalportal/      # Core Spring Boot application source
│   │   │       ├── controller/         # Spring MVC HTTP request controllers
│   │   │       ├── model/              # JPA entities (Employee, Patient, Appointment, etc.)
│   │   │       ├── repository/         # Spring Data JpaRepository interfaces
│   │   │       ├── service/            # Business logic & Facade service layer
│   │   │       └── util/               # Password hashing & Apache POI reporting utilities
│   │   ├── resources/
│   │   │   └── application.properties  # Database, JPA & JSP configuration
│   │   └── webapp/
│   │       ├── css/                    # Custom stylesheets
│   │       ├── img/                    # Logos & UI assets
│   │       ├── js/                     # Client-side validation & interactivity
│   │       └── WEB-INF/
│   │           └── jsp/                # Role-based JSP views (Admin, Doctor, Patient, etc.)
│   └── test/                           # Spring Boot tests
├── pom.xml                             # Maven dependencies & WAR build configuration
└── README.md                           # Project documentation
```

---

## 📊 Agile Development Summary

Medisphere was delivered over **14 weeks** across **4 Agile Sprints**:

- **Sprint 1 (Weeks 4–5):** Patient and doctor registration/login, profile management, initial appointment booking, and doctor schedules.
- **Sprint 2 (Weeks 6–8):** Receptionist scheduling and conflict checking, digital lab orders and report uploads, pharmacist prescription/inventory views, and basic invoice generation.
- **Sprint 3 (Weeks 9–11):** Executive admin monitoring dashboard, patient medical history access, doctor profile/availability management, and pharmacy prescription/inventory CRUD.
- **Sprint 4 (Weeks 12–13):** Admin user lifecycle management, custom date-range operational reporting, billing status tracking, and final integration testing.

---

## 🧑‍💻 Authors & Acknowledgments

Developed by **Group PGNO-206** (`2025-Y2-S1-MLB-B11G1-06`) for the **SE2030 Software Engineering** module at SLIIT:

| Team Member | Student ID | Agile Role | Assigned Module |
| :--- | :--- | :--- | :--- |
| **[Rasanjana S.P.](https://github.com/IT24102936)** | `IT24102936` | **Product Owner** | System Administration & Reporting |
| **Maheepala S.A.D.A.O.** | `IT24102901` | **Team Leader / Scrum Master** | Digital Prescriptions, Medical Records & Pharmacy |
| **Jayasinghe T.T.A.** | `IT24102807` | Developer | Doctor & Profile Management |
| **Nayakarathne R.M.U.K.** | `IT24102939` | Developer | Patient & Profile Management |
| **Sivasankar P.** | `IT24102973` | Developer | Appointment Scheduling & Management |
| **Nayakarathna N.M.S.S.** | `IT24102925` | Developer | Billing & Invoice Management |

We acknowledge the guidance and support of the lecturers and teaching staff of the **Software Engineering (SE2030)** module at the **Faculty of Computing, Sri Lanka Institute of Information Technology (SLIIT)**.

---

## 📌 Scope & Future Enhancements

- **Current Scope:** Exclusively a web-based Java application featuring simulated payment checkout flows and pre-defined date-range reporting (no native mobile app or live video calls).
- **Future Enhancements:**
  - **Real-Time Notifications:** Automated SMS and email reminders for upcoming appointments, published lab reports, and pending invoices.
  - **Online Payment Gateway Integration:** Live payment processing through third-party banking or gateway APIs.
  - **Video Consultations:** Built-in teleconsultation video support for virtual doctor-patient appointments.

---

## 📜 License

This project is licensed under the **MIT License** — see the `LICENSE` file for details.
