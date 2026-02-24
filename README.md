# 🚀 TubeBoost AI – AI Powered YouTube SEO Optimization Platform

TubeBoost AI is a full-stack AI-powered web application that helps YouTubers generate high-CTR, SEO-optimized video titles, descriptions, tags, and hashtags using OpenAI.

Built with Spring Boot (Java 17), Angular, and MySQL, this platform enables content creators to improve video discoverability, increase rankings, and boost traffic with intelligent AI-driven content generation.

---

## 🌟 Features

- 🔐 Secure User Authentication (JWT + Spring Security)
- 🧠 AI-generated YouTube Titles (High CTR optimized)
- 📝 SEO-friendly Video Descriptions
- 🔎 Trending Tags & Hashtag Generation
- 📜 Generation History Tracking
- 🗑 Delete Previous Generations
- 📊 Admin Dashboard (User & Usage Overview)
- ⚡ RESTful API Architecture
- 🛡 Encrypted Passwords using BCrypt
- 🌍 CORS Configured for Frontend Integration

---

## 🛠 Tech Stack

### Backend
- Spring Boot (Java 17)
- Spring Security + JWT
- Maven
- OpenAI API Integration

### Frontend
- Angular (Latest Version)
- Angular Material UI
- Reactive Forms
- HTTP Interceptor (JWT)

### Database
- MySQL

---

## 🗄 Database Schema

### users
| Field | Type |
|-------|------|
| id | BIGINT (PK) |
| name | VARCHAR |
| email | VARCHAR (Unique) |
| password | VARCHAR |
| role | VARCHAR |
| created_at | TIMESTAMP |

### generations
| Field | Type |
|-------|------|
| id | BIGINT (PK) |
| topic | VARCHAR |
| titles | TEXT |
| description | LONGTEXT |
| tags | TEXT |
| hashtags | TEXT |
| user_id | BIGINT (FK) |
| created_at | TIMESTAMP |

---

## ⚙️ Installation & Setup Guide

### 🔹 Prerequisites

Make sure you have installed:

- Java 17
- Node.js (v18+ recommended)
- Angular CLI
- MySQL Server
- Maven

---

# 🔧 Backend Setup (Spring Boot)

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/tubeboost-ai.git
cd tubeboost-ai/backend
