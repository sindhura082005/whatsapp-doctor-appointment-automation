# 🏥 AI-Powered Doctor Appointment Booking System
### WhatsApp + n8n + Google Gemini AI + Stripe 

An AI-driven doctor appointment booking system that allows patients to book, cancel, and reschedule appointments through WhatsApp using an intelligent n8n AI agent.

---

## 🚀 Project Overview

This project demonstrates how to build a real-world AI agent using **n8n**, **WhatsApp Business Cloud API**, and **Google Gemini**.  
The AI agent understands natural language messages from users and performs appointment-related actions automatically.

---

## 🛠️ Tech Stack

- **n8n** – Workflow Automation & AI Agent Orchestration  
- **WhatsApp Business Cloud API** – Patient Interaction  
- **Google Gemini API** – Conversational AI & Intent Detection  
- **Google Sheets** – Appointment & Patient Data Storage  

---

## 🧩 System Architecture

1. Patient sends a message via WhatsApp
2. WhatsApp Cloud API triggers n8n workflow
3. AI Agent processes intent using Gemini LLM
4. Memory stores conversation context
5. Tool actions update appointment records
6. Response sent back to WhatsApp

---

## ✨ Features

- 📅 Book doctor appointments
- ❌ Cancel appointments
- 🔄 Reschedule appointments
- 🧠 AI-powered natural language understanding
- 💾 Persistent conversation memory
- 📊 Google Sheets backend for appointments

---


## 🗂️ Data Schema (Google Sheets)

| Column Name | Description |
|------------|-------------|
| Patient Name | Name of patient |
| Phone Number | WhatsApp number |
| Appointment_id | Appointment ID |
| Patient_id | Patient ID |
| Appointment Date | Scheduled date |
| Time Slot | Appointment time |
| Status | Booked / Cancelled / Rescheduled |
| Payment_intent | payment_intent_status |

---

## 📸 Screenshots

<img width="1920" height="1080" alt="git1" src="https://github.com/user-attachments/assets/a096dccf-d4be-494a-907a-82085c78ddf2" />
<img width="960" height="474" alt="git2" src="https://github.com/user-attachments/assets/beb0d5fc-db14-4eaa-9c5b-e957e276324a" />
<img width="1920" height="1080" alt="gitentire" src="https://github.com/user-attachments/assets/25fac942-3c85-4372-9b43-67a20f14c452" />
<img width="960" height="540" alt="PatientSheet" src="https://github.com/user-attachments/assets/80904215-75d9-41b0-ae15-6e2f6de4ed56" />
<img width="960" height="540" alt="AppointmentSheet" src="https://github.com/user-attachments/assets/11e1d4d9-80ed-4e67-8838-9a6c65787683" />
<img width="960" height="540" alt="gitpayment" src="https://github.com/user-attachments/assets/7fd634c0-d323-45fa-ba31-712234d7a555" />









