Invoice & Vendor Payment Tracker

A full-stack web application for tracking budgets, orders, invoices and vendor payments, with approval workflows and role-based access.

Features
Dashboard
Budgets, budget subcategories and OPEX allocation
Vendor, customer and order management
Invoice tracking with approval requests
Payment recording
Excel import/export for orders and invoices
Email notifications for approvals (SMTP)
JWT authentication with Argon2 password hashing
Tech Stack
Layer	Technology
Frontend	React 18, TypeScript, Vite, React Router, Axios
Backend	Python, FastAPI, SQLAlchemy 2, Alembic, Pydantic
Database	MySQL
Project Structure
├── backend/
│   ├── app/          # API routes, models, schemas, services
│   ├── alembic/      # Database migrations
│   └── tests/
├── frontend/
│   └── src/          # Pages, components, API clients
└── docs/             # API, database and requirements notes
Getting Started
Prerequisites

Python 3.10+, Node.js 18+ and MySQL 8+.

1. Clone
bash
git clone https://github.com/akashdutta392004-dev/Invoice_traking-.git
cd Invoice_traking-
2. Backend
bash
cd backend
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt

Create an empty MySQL database, then create backend/.env:

env
DATABASE_URL=mysql+pymysql://USER:PASSWORD@localhost:3306/invoice_tracker
SECRET_KEY=replace-with-a-long-random-string
SMTP_HOST=smtp.office365.com
SMTP_PORT=587
SMTP_USERNAME=you@example.com
SMTP_PASSWORD=your-smtp-password
EMAIL_SENDER=you@example.com

# Optional
IT_HEAD_EMAIL=
ACCOUNTS_EMAIL=
PUBLIC_BACKEND_URL=
ACTIONABLE_MESSAGE_ORIGINATOR=

Run the migrations, create users and start the server:

bash
alembic upgrade head
python create_it_head.py       # IT_HEAD account
python create_user.py          # ADMIN, ACCOUNTS or VIEWER
uvicorn app.main:app --reload
3. Frontend

In a second terminal:

bash
cd frontend
npm install
npm run dev

Open http://localhost:5173. Requests to /api are proxied to the backend on port 8000.

API Documentation

With the backend running, Swagger UI is at http://127.0.0.1:8000/docs.

Author

Akash Dutta, built during an SDE internship at Skipper Limited. GitHub
