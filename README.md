# TruckOS: Full-Stack HOS Compliance & Audit Suite

TruckOS is a professional-grade Hours of Service (HOS) simulation and audit platform designed for the trucking industry. It utilizes a robust state-machine engine to enforce FMCSA regulations with minute-level precision.

## 🚀 Key Features
- **HOS State Machine**: Strict enforcement of 11h driving, 14h duty, 8h break, and 70h/8-day cycle rules.
- **Audit-Ready Timeline**: Every transition includes a "Compliance Reason" explanation for auditors.
- **ELD Log Visualizer**: FMCSA-compliant grid with vertical transition indicators for daily record of duty.
- **Auto-Routing**: Real-time routing with fuel stop and mandatory rest period interpolation.
- **Cycle Recovery**: Full implementation of the 34-hour restart logic.

## 🛠 Technology Stack
- **Backend**: Django 6.0 + Django REST Framework
- **Frontend**: React (Vite) + Tailwind CSS + Lucide Icons
- **Mapping**: Leaflet.js + OpenStreetMap/OSRVM

## 📦 Project Structure
- `/trucking_backend`: Django API and the core HOS Logic Engine.
- `/trucking_frontend`: React UI for dashboard and audit visualization.

## 🚦 Getting Started

### Backend
1. `cd trucking_backend`
2. `pip install -r requirements.txt`
3. `python manage.py runserver`

### Frontend
1. `cd trucking_frontend`
2. `npm install`
3. `npm run dev`

## 🌍 Deployment
- **Backend**: Ready for Railway/Heroku/Vercel (Procfile included).
- **Frontend**: Ready for Vercel/Netlify. 
- *Ensure `VITE_API_URL` environment variable is set in the frontend.*
