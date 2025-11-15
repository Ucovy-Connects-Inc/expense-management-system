# expense-management-system
A full-stack Expense Management System built with Streamlit (frontend) and FastAPI (backend).  The system enables users to record, categorize, and visualize their expenses through an interactive dashboard, while the backend provides RESTful APIs for efficient data handling and reporting.
# 💰 Expense Management System

A full-stack **Expense Management System** built using **Streamlit (frontend)** and **FastAPI (backend)**.  
This project enables users to **record**, **categorize**, and **visualize** their daily expenses through an interactive dashboard, while the backend provides **RESTful APIs** for efficient data handling, analytics, and reporting.

---

## 🧭 Table of Contents
- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup Instructions](#setup-instructions)
- [API Endpoints](#api-endpoints)
- [Screenshots](#screenshots)
- [Future Enhancements](#future-enhancements)
- [License](#license)

---

## 🧩 Project Overview

The **Expense Management System** provides an easy and efficient way to manage personal or business expenses.  
It integrates a **Streamlit web interface** with a **FastAPI backend**, allowing real-time data entry, retrieval, and visualization.

**Key Objectives:**
- Simplify daily expense tracking through an intuitive UI.
- Offer visual insights into spending patterns and trends.
- Provide flexible APIs for integration with other systems or dashboards.

---

## 🏗️ Architecture

```mermaid
flowchart LR
A[User Interface (Streamlit)] -->|REST API Calls| B[FastAPI Backend]
B --> C[(SQLite / PostgreSQL Database)]
B --> D[Data Processing & Validation]
A --> E[Visualization Layer]
E --> F[Matplotlib / Plotly Charts]

⚙️ Features

✅ Add, update, and delete expenses
✅ Categorize expenses (e.g., Food, Travel, Utilities)
✅ View total and category-wise summaries
✅ Generate visual charts for monthly and yearly spending
✅ RESTful APIs for data management and integration
✅ Modular code structure for easy scalability

🧠 Tech Stack
Layer	Technology
Frontend	Streamlit
Backend	FastAPI
Database	SQLite / PostgreSQL
Data Visualization	Matplotlib, Plotly
Testing	Pytest
Environment	Python 3.10+
📁 Project Structure
expense-management-system/
├── frontend/
│   └── app.py
├── backend/
│   ├── main.py
│   ├── models.py
│   └── database.py
├── tests/
│   ├── test_api.py
│   └── test_ui.py
├── requirements.txt
└── README.md

🚀 Setup Instructions
1️⃣ Clone the Repository
git clone https://github.com/<your-username>/expense-management-system.git
cd expense-management-system

2️⃣ Create Virtual Environment
python -m venv venv
source venv/bin/activate   # For macOS/Linux
venv\Scripts\activate      # For Windows

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Run the FastAPI Backend
cd backend
uvicorn main:app --reload

5️⃣ Run the Streamlit Frontend
cd frontend
streamlit run app.py

📡 API Endpoints
Method	Endpoint	Description
POST	/expenses/	Add a new expense
GET	/expenses/	Get all expenses
GET	/expenses/{id}	Get a specific expense
PUT	/expenses/{id}	Update an expense
DELETE	/expenses/{id}	Delete an expense


🔮 Future Enhancements

Add user authentication (JWT-based login)

Support export to Excel/CSV

Integrate with Google Sheets or financial APIs

Add AI-based expense categorization

📜 License

This project is licensed under the MIT License — you’re free to use, modify, and distribute it with attribution.


Developed as part of ongoing data engineering and full-stack learning projects.
