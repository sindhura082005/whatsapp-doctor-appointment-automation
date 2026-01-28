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

<img width="1920" height="1080" alt="git1" src="https://github.com/user-attachments/assets/e6c54a87-2d30-48f9-a503-58142cb92baa" />
<img width="960" height="474" alt="git2" src="https://github.com/user-attachments/assets/3a29c5f2-cefc-4479-890f-c2c2dc440c38" />
<img width="1920" height="1080" alt="gitentire" src="https://github.com/user-attachments/assets/a4d7228b-95fc-477a-b942-460384f104f2" />
<img width="960" height="540" alt="PatientSheet" src="https://github.com/user-attachments/assets/54de0f5b-79d1-4503-bf17-33508ecb7dda" />
<img width="960" height="540" alt="AppointmentSheet" src="https://github.com/user-attachments/assets/f4df5750-1a56-46fb-ae00-3c6b78f7493b" />
<img width="960" height="540" alt="gitpayment" src="https://github.com/user-attachments/assets/ea573681-1d58-4999-83dd-d88eae3831a4" />
