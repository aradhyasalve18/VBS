# Virtual Banking System (VBS) 🏦

A modern, secure web-based banking application built with **Java Spring Boot** and **MySQL**, featuring a premium, animated glassmorphism user interface.

## 🌟 Key Features
- **Secure Authentication:** Robust user login and registration system.
- **Interactive Dashboard:** A clean, intuitive dashboard to manage personal finances.
- **Transaction History & Passbook:** Easily track and view digital passbook entries and past transactions.
- **Admin Controls:** Dedicated administrative panel for managing banking operations.
- **Premium UI/UX:** Highly dynamic, responsive frontend utilizing modern CSS techniques like floating animations, pulsing elements, and frosted glass (Glassmorphism) effects over a moving gradient background.

## 🛠️ Technology Stack
- **Backend:** Java, Spring Boot, Spring Data JPA / Hibernate
- **Frontend:** HTML5, Modern CSS3 (Animations & Glassmorphism), Thymeleaf templates
- **Database:** MySQL
- **Build Tool:** Maven

## 🚀 How to Run Locally
1. Clone this repository to your local machine.
2. Ensure you have MySQL installed and running. Create a database named `spring111`.
3. **Security First:** This project does not hardcode passwords. You must set an environment variable named `DB_PASSWORD` with your MySQL root password before running.
4. Run the application using Maven:
   ```bash
   ./mvnw spring-boot:run
   ```
5. Access the application in your browser at `http://localhost:8081`

---
*Built with ❤️ to demonstrate secure backend architecture combined with state-of-the-art frontend aesthetics.*
