Creating a README file.
# Social Media Backend – Group Project

## 📌 Project Overview

This is the backend API for the Social Media Platform built with:

- Spring Boot
- MySQL
- JPA / Hibernate
- Google OAuth (to be configured later)

Each team member will run the project locally using their own MySQL instance.

---

# 🚀 Getting Started (For All Team Members)

Follow these steps before starting development.

---

## 1️⃣ Install Required Software

Make sure you have:

- Java 17 or 21
- IntelliJ IDEA
- MySQL Server
- MySQL Workbench

---

## 2️⃣ Create Local Database

Open MySQL Workbench and run:

```sql
CREATE DATABASE socialmedia;


Then In app propertiie you must do this

spring.datasource.url=jdbc:mysql://localhost:3306/socialmedia
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

root is your local dabaset and then put your password
