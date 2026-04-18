# SmartFin_API

A full-stack internal management platform built to streamline operations 
for a real estate financing consultancy — handling project tracking, 
loan simulation, and automated data export.

> Built as a proactive portfolio project; concept validated when selected 
> for an internship at Smart-Capital, the Montreal-based real estate 
> consultancy that inspired it.

## Demo

[Watch Demo Video]( https://share.descript.com/view/B1VyfLR4RN3 )

## Features

- **Project Management** — Full CRUD for real estate financing files 
  (status tracking: pending → in_progress → approved/rejected)
- **Loan Simulator** — Instant monthly payment and total cost calculation 
  based on amount, interest rate, and duration
- **Data Export** — Export project lists to Excel (.xlsx) and sync to 
  Google Sheets via API
- **Responsive UI** — Fully responsive React frontend optimized for 
  desktop, tablet, and mobile

## Tech Stack

**Backend**
- FastAPI + Uvicorn
- PostgreSQL + SQLAlchemy ORM
- Pydantic for data validation
- openpyxl (Excel export)
- Google Sheets API

**Frontend**
- React + Vite
- React Router
- CSS Modules
- Fetch API

