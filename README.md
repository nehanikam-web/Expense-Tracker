# Expense Tracker

A full-stack expense tracker built with React, Node/Express and MongoDB.

## Features
- Add income and expense transactions
- Balance, total income and total expense at a glance
- Spending breakdown by category
- Filter by All / Income / Expense
- Delete transactions

## Tech stack
React (Vite), Express, MongoDB (Mongoose)

## Run locally

MongoDB must be running locally (or use a MongoDB Atlas URL).

### Backend
```
cd backend
npm install
copy .env.example .env     (Mac/Linux: cp .env.example .env)
npm run dev
```

### Frontend (new terminal)
```
cd frontend
npm install
npm run dev
```
Open http://localhost:5173

## API
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/transactions?type=income\|expense | List transactions |
| GET | /api/transactions/summary | Totals and category breakdown |
| POST | /api/transactions | Create a transaction |
| DELETE | /api/transactions/:id | Delete a transaction |
