# ManAshray – Technical Documentation

ManAshray is a web-based student mental wellness platform that provides self-assessment tools, peer interaction, wellness tracking, and confidential counselor appointment booking. The application is designed with a modular architecture, responsive UI, and scalable deployment suitable for academic and hackathon environments.

Live Application: https://man-ashray-s3he.vercel.app/

---

## System Overview

ManAshray follows a client-centric web architecture emphasizing accessibility, usability, and data privacy. The system allows students to assess mental well-being, track emotional health, and seek peer or professional support in a secure environment.

Core modules:
- User Interface and Navigation
- Self-Assessment Engine
- Peer Support Forum
- Appointment Scheduling
- Progress Tracking and Insights

---

## Architecture

The platform follows a frontend-driven modular architecture.

- Presentation Layer  
  Handles UI rendering, responsiveness, and user interactions.

- Application Logic Layer  
  Manages assessment scoring, form handling, and client-side logic.

- Data Handling Layer  
  Stores assessment responses, reflection logs, and booking details.

- Deployment Layer  
  Cloud-hosted with continuous deployment support.

---

## Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript (ES6+)

### Backend (if applicable)
- Node.js / Firebase (update as per implementation)
- REST or serverless APIs

### Deployment
- Vercel

---

## Functional Modules

### Self-Assessment Engine
- Implements structured questionnaires for stress, anxiety, and depression
- Score-based evaluation with predefined thresholds
- Generates user-readable feedback

### Peer Support Forum
- Discussion-based interaction model
- Supports anonymous or semi-anonymous participation
- Moderation-ready structure

### Counselor Booking System
- Slot-based appointment scheduling
- Prevents overlapping bookings
- Designed for confidentiality

### Wellness Tracking
- Stores reflection history and assessment results
- Enables emotional trend monitoring

---

## Security and Privacy

- Minimal collection of personally identifiable information
- Client-side input validation
- Logical separation of sensitive data
- Ethical handling of mental health information

---

## Installation and Setup

### Prerequisites
- Git
- Node.js (if backend is used)
- Modern web browser

### Local Setup

```bash
git clone https://github.com/your-username/manashray.git
cd manashray
npm install
npm run dev
