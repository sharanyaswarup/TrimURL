# TrimURL 🔗

A full-stack URL shortener with analytics, security checks, and link management features built using Java Spring Boot.

---

## 📌 Overview

TrimURL is a URL shortening platform that allows users to create short links, track analytics, and ensure link safety before sharing.

---

## ✨ Features

* 🔗 Shorten long URLs
* 🔒 URL security check (phishing detection)
* 📊 Click analytics with time tracking
* ⏳ Link expiry and scheduling
* 🚫 Enable / Disable links
* 📱 Instagram bio preview tool
* 👤 User authentication (Spring Security)

---

## 🛠️ Tech Stack

### Backend

* Java 17
* Spring Boot
* Spring Security

### Frontend

* Thymeleaf

### Database

* MongoDB

### Other Tools

* Maven
* Docker (deployment)

---

## ⚙️ Key Functionalities

### 1. URL Shortening

* Generates short codes (MD5-based)
* Stores mapping of original URL

### 2. Security Check

* Validates:

  * HTTPS usage
  * Suspicious domains (.tk, .ml, etc.)
  * Phishing keywords
  * Raw IP usage

### 3. Analytics

* Tracks:

  * Total clicks
  * Click timestamps
  * Time-based trends

### 4. Link Management

* Enable / disable links
* Scheduled auto-disable
* Expiry tracking

---

## 🧠 OOP Concepts Used

* Encapsulation → Model classes
* Inheritance → Repository interfaces
* Polymorphism → Spring Security services
* Abstraction → Service & repository layers

---

## 🗂️ Project Structure

* User → stores user data
* UrlDocument → stores URL info + analytics
* UrlService → business logic
* UrlController → API endpoints
* SecurityConfig → authentication setup

---

## 🔐 Authentication

* Spring Security
* BCrypt password hashing
* Custom UserDetailsService

---

## 📊 Database Schema

### Users

* id, email, name, password

### URLs

* shortCode
* originalUrl
* clicks
* expiry
* status (active/disabled)

---

## 🧪 Features Demonstrated

* Real-time analytics dashboard
* Scheduled tasks for expiry
* Secure URL validation system
* Interactive UI with preview tools

---

## 🚀 Deployment

* Docker-based deployment
* Cloud hosting with CDN (Cloudflare mentioned in report)

---

## 📈 Future Enhancements

* QR code generation
* Advanced analytics dashboard
* Custom domain support
* Rate limiting

---
