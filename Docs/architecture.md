
# StockFlow - System Architecture

## 1. Architecture Overview

StockFlow uses a three-part architecture consisting of a React frontend, a Laravel backend, and a C++ analysis engine.

MySQL is used as the main database.

## 2. Technologies

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Laravel (PHP) |
| Database | MySQL |
| Analysis Engine | C++ |
| Communication | REST API / JSON |
| Version Control | Git and GitHub |

## 3. System Components

### Frontend - React
- Displays the user interface.
- Allows users to manage products.
- Displays inventory statistics.
- Communicates with Laravel through HTTP requests.

### Backend - Laravel
- Handles application logic.
- Provides REST API endpoints.
- Validates user input.
- Manages database operations.
- Communicates with the C++ engine.

### Database - MySQL
- Stores users, products, categories, and stock movements.
- Maintains inventory information.

### C++ Engine
- Receives inventory data in JSON format.
- Calculates inventory statistics.
- Identifies low-stock products.
- Generates restocking recommendations.
- Returns results in JSON format.

## 4. Communication Flow

1. The user interacts with the React frontend.
2. React sends an HTTP request to Laravel.
3. Laravel validates the request and accesses MySQL.
4. Laravel sends inventory data to the C++ engine when analysis is needed.
5. C++ processes the data and returns JSON.
6. Laravel sends the results to React.
7. React displays the results.

## 5. Architecture Diagram

```text
       USER
        |
        v
   REACT FRONTEND
        |
     REST API
        |
        v
   LARAVEL BACKEND
      /       \
     v         v
  MYSQL     C++ ENGINE
  DATABASE      |
                v
          JSON RESPONSE
```

## 6. Design Decisions

- Laravel is responsible for storing and managing inventory data.
- C++ is responsible only for inventory analysis and calculations.
- React communicates only with Laravel.
- Laravel communicates with the C++ engine using JSON.
- The C++ engine does not directly access the database.
