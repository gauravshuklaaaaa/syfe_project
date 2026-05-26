# 💰 Personal Finance Manager API

A production-ready REST API built with **Java 21 + Spring Boot 3** for managing personal finances.

## Features
- ✅ JWT-based user registration & authentication
- ✅ Full CRUD for transactions (INCOME / EXPENSE)
- ✅ Savings goals with auto-completion & progress tracking
- ✅ Financial reports (summary, monthly, custom date range)
- ✅ Input validation & global error handling
- ✅ H2 (dev) + PostgreSQL (prod) support
- ✅ 25 integration tests

---

## Tech Stack
| Layer | Technology |
|-------|-----------|
| Language | Java 21 |
| Framework | Spring Boot 3.2.3 |
| Security | Spring Security + JWT (jjwt 0.12.5) |
| Database | H2 (dev) / PostgreSQL (prod) |
| ORM | Spring Data JPA / Hibernate |
| Validation | Jakarta Validation |
| Build | Maven 3.8+ |
| Deploy | Render |

---

## Quick Start

### Prerequisites
- Java 21+
- Maven 3.8+

### Run locally
```bash
git clone <your-repo-url>
cd finance-manager
mvn spring-boot:run
# API available at http://localhost:8080
# H2 Console: http://localhost:8080/h2-console
```

### Run tests
```bash
mvn test
```

---

## API Reference

### Authentication

#### Register
```http
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "secret123"
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "secret123"
}
```

> All subsequent requests require: `Authorization: Bearer <token>`

---

### Transactions

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/transactions` | Create transaction |
| GET | `/api/transactions` | List all (with optional filters) |
| GET | `/api/transactions/{id}` | Get by ID |
| PUT | `/api/transactions/{id}` | Update |
| DELETE | `/api/transactions/{id}` | Delete |

**Query params for GET /api/transactions:**
- `type=INCOME` or `type=EXPENSE`
- `category=Food`
- `startDate=2025-01-01&endDate=2025-01-31`

**Request body:**
```json
{
  "description": "Monthly Salary",
  "amount": 5000.00,
  "type": "INCOME",
  "category": "Salary",
  "date": "2025-01-15"
}
```

---

### Savings Goals

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/savings-goals` | Create goal |
| GET | `/api/savings-goals` | List all (optional `?status=IN_PROGRESS`) |
| GET | `/api/savings-goals/{id}` | Get by ID |
| PATCH | `/api/savings-goals/{id}` | Partial update |
| DELETE | `/api/savings-goals/{id}` | Delete |

**Request body:**
```json
{
  "name": "Emergency Fund",
  "targetAmount": 10000.00,
  "currentAmount": 2500.00,
  "targetDate": "2026-12-31"
}
```

**Response includes:**
- `progressPercentage` – auto-calculated (0–100)
- `status` – auto-set to `COMPLETED` when `currentAmount >= targetAmount`

---

### Reports

| Endpoint | Description |
|----------|-------------|
| `GET /api/reports/summary` | All-time income, expenses, net balance + category breakdown |
| `GET /api/reports/monthly?year=2025&month=1` | Monthly report |
| `GET /api/reports/custom?startDate=2025-01-01&endDate=2025-03-31` | Custom date range |

**Sample response:**
```json
{
  "success": true,
  "data": {
    "totalIncome": 5000.00,
    "totalExpenses": 1500.00,
    "netBalance": 3500.00,
    "expensesByCategory": {
      "Food": 300.00,
      "Housing": 1200.00
    },
    "incomeByCategory": {
      "Salary": 5000.00
    },
    "period": "2025-01"
  }
}
```

---

## Deploy to Render

1. Push code to a public GitHub repository
2. Go to [render.com](https://render.com) → New → Blueprint
3. Connect your repo (Render will detect `render.yaml`)
4. Set environment variables:
   - `DATABASE_URL` – auto-set from blueprint
   - `JWT_SECRET` – auto-generated
5. Deploy!

**Or manual setup:**
- New Web Service → Java → Build: `mvn clean package -DskipTests`
- Start: `java -Dspring.profiles.active=prod -jar target/finance-manager-1.0.0.jar`
- Add PostgreSQL database and set `DATABASE_URL`

---

## Project Structure

```
src/
├── main/java/com/finance/manager/
│   ├── FinanceManagerApplication.java
│   ├── config/          SecurityConfig.java
│   ├── controller/      Auth, Transaction, SavingsGoal, Report
│   ├── dto/             Request/Response DTOs
│   ├── entity/          User, Transaction, SavingsGoal
│   ├── exception/       GlobalExceptionHandler
│   ├── repository/      JPA Repositories
│   ├── security/        JWT filter, UserDetailsService, JwtUtil
│   └── service/         Business logic
└── test/java/com/finance/manager/
    └── FinanceManagerApplicationTests.java  (25 tests)
```

---

## Test Coverage (25 tests)

| Module | Tests |
|--------|-------|
| Auth | Register, duplicate email, login, wrong password, unauthorized access |
| Transactions | Create income/expense, list all, filter by type/category/date, get by ID, update, delete, not found |
| Savings Goals | Create, list all, auto-complete on full funding, filter by status, delete |
| Reports | Overall summary, monthly, custom range, empty state |
| Validation | Missing fields, invalid email |
