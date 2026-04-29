
# Visitor Analytics & Logging System

## 📌 Overview

This project is a full-stack Visitor Analytics System that tracks and logs user visit data including device, browser, OS, IP address, and geolocation.

It consists of:

* A modern frontend UI (deployed on Vercel)
* A backend analytics service (deployed on Render)
* MongoDB Atlas for data storage



## 🚀 Live Demo

Frontend Repo:
https://github.com/rajwardhansingh2708/bio-frontend.git

Backend Repo:
https://github.com/rajwardhansingh2708/bio-tracker

---

## 🎨 Frontend Features

* Animated gradient background
* Glassmorphism UI (bento-grid layout)
* Responsive design (mobile-friendly)
* Social media link interface
* Silent visitor tracking via API

---

## ⚙️ Backend Features

* Device, browser, OS detection (UAParser)
* IP tracking and geolocation lookup
* MongoDB-based persistent logging
* REST API endpoints
* Health monitoring endpoint
* Secure environment configuration

---

## 🔗 API Endpoints

| Method | Route             | Description                      |
| ------ | ----------------- | -------------------------------- |
| GET    | `/`               | Tracks and logs visitor metadata |
| GET    | `/health`         | Health check endpoint            |
| GET    | `/mysecretvisits` | Returns stored visit logs        |

---

## 🧱 Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript (Fetch API)
* Font Awesome
* Vercel

### Backend

* Node.js
* Express.js
* MongoDB (Mongoose)
* UAParser
* Axios
* Render

---

## 🏗️ Architecture

User → Frontend (Vercel)
→ Backend (Render)
→ MongoDB Atlas
→ Geo-IP API

---

## ☁️ Deployment

* Frontend deployed on Vercel with CI/CD
* Backend deployed on Render
* Database hosted on MongoDB Atlas

---

## 💡 Key Highlights

* Real-world full-stack project
* API integration + analytics tracking
* Cloud deployment & monitoring
* Clean UI with modern design

---

Overview


This is the frontend interface for the Visitor Analytics \& Logging System.

It is a responsive, animated landing page that displays social media links in a modern bento-grid style UI. The frontend integrates with a backend analytics service to silently log visitor metadata.







\## Features



\- Animated gradient background

\- Glassmorphism card UI

\- Responsive grid layout

\- Social media icon branding

\- Silent backend visitor tracking

\- Mobile-friendly design



---



\## Live Demo



Deployed on Vercel:

https://raj-handles-it.vercel.app/



---



\## Backend Integration



This frontend sends a request to:



Backend Repository:

https://github.com/rajwardhansingh2708/bio-tracker



---



\## Tech Stack



\- HTML5

\- CSS3

\- Font Awesome

\- JavaScript (Fetch API)

\- Vercel (Hosting)



---



\## Architecture



User → Vercel Frontend  

Frontend → Render Backend  

Backend → MongoDB Atlas  

Backend → Geo-IP API  



---



\## Deployment



Deployed using Vercel with automatic CI/CD from GitHub.

This is a production-ready backend service that captures request-level metadata including device type, browser, OS, IP address, and geolocation. The system stores structured visit logs in MongoDB for analysis.



It demonstrates backend API development, third-party API integration, secure configuration using environment variables, and cloud deployment with uptime monitoring.



Features



Device, browser, and OS detection using UAParser



IP extraction and geolocation lookup



MongoDB-based persistent visit logging



RESTful API endpoints



Health monitoring route to prevent cold-start issues



Secure environment variable configuration



Cloud deployment (Render backend + Vercel frontend)



| Method | Route             | Description                                 |

| ------ | ----------------- | ------------------------------------------- |

| GET    | `/`               | Tracks and logs visitor metadata            |

| GET    | `/health`         | Health check endpoint for uptime monitoring |

| GET    | `/mysecretvisits` | Returns stored visit logs                   |



Tech Stack



Node.js



Express.js



MongoDB (Mongoose)



UAParser



Axios



Render (Backend Hosting)



Vercel (Frontend Hosting)

Deployment



The backend is deployed on Render with environment-based configuration. Cold-start latency is mitigated using a dedicated health monitoring route.



Architecture



Frontend (Vercel)

→ Backend (Render)

→ MongoDB Atlas

→ External Geo-IP API


