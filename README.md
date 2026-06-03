# 🧠 QueryMind: Text-to-SQL Pro
> **Your Intelligent AI-Powered SQL Assistant & Sandbox**

[![Live Demo](https://img.shields.io/badge/Live_Demo-querymind--ebon.vercel.app-blue?style=for-the-badge)](https://querymind-ebon.vercel.app)
[![Tech Stack](https://img.shields.io/badge/Tech_Stack-FastAPI%20%7C%20Next.js%20%7C%20SQLite%20%7C%20Gemini-indigo?style=for-the-badge)](#-tech-stack)

QueryMind is a full-stack, AI-driven Database Playground allowing users to explore, query, and manage an e-commerce database using natural language. Users can write queries in plain English, and QueryMind translates them into optimized SQLite statements, explains them in technical or business terms, executes them live, and supports direct inline record editing.

---

## 📸 Application Preview

Here is the application's interface in action:

### 1. Natural Language Input (Query Mode)
The intuitive query workspace allows typing human-readable questions (such as sorting customer spendings) and triggers AI generation.

![Query Mode Input](images/query_mode_input.png)

### 2. Generated SQL & Data Results
QueryMind outputs optimized SQLite syntax with a direct explanation option, executing the query against the database and returning live records.

![Generated SQL and Results](images/query_mode_results.png)

---

## ⚙️ How It Works (System Architecture)

QueryMind establishes a reactive flow between the Next.js user interface, a Python FastAPI backend server, and the Google Gemini API.

```mermaid
sequenceDiagram
    autonumber
    actor User as User Interface
    participant FE as Next.js Frontend
    participant BE as FastAPI Backend
    participant DB as SQLite Database
    participant LLM as Google Gemini (2.5-flash-lite)

    Note over FE, DB: Initialization
    FE->>BE: POST /reset
    BE->>DB: Drop tables & recreate
    BE->>DB: Seed initial users, products, orders
    BE-->>FE: Return Reset Success

    Note over FE, LLM: 1. Generate & Execute Query
    User->>FE: Input Natural Language Question
    FE->>BE: POST /query { question }
    BE->>LLM: generate_content(schema_info + rules + question)
    LLM-->>BE: Return raw SQL
    alt Query is SELECT
        BE->>DB: Execute SELECT query
        DB-->>BE: Return row results
    end
    BE-->>FE: Return { sql, results, error }
    FE-->>User: Display SQL and Results Grid

    Note over FE, LLM: 2. Explain SQL Code
    User->>FE: Click "Explain Query"
    FE->>BE: POST /explain { sql }
    BE->>LLM: generate_content(rules + sql)
    LLM-->>BE: Return business-friendly explanation
    BE-->>FE: Return explanation text
    FE-->>User: Display formatted explanation card

    Note over FE, DB: 3. Commit Mutations (UPDATE/DELETE/INSERT)
    User->>FE: Click "Apply to Database" (for write queries) OR Edit cell in Explorer
    FE->>BE: POST /execute { sql }
    BE->>DB: Execute SQL & DB Commit
    alt Exception Occurs
        BE->>DB: DB Rollback
    end
    BE-->>FE: Return Execution Success/Error
    FE-->>User: Refresh View & show updated state
```

---

## 📂 Codebase structure & File Guide

Below is the directory tree of the project. Click the filenames to jump directly into the source code:

*   [querymind/](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind) (Project Root)
    *   [backend/](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend) (FastAPI Server)
        *   [main.py](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/main.py): Entry point defining the FastAPI routing configuration, CORS rules, and API endpoints.
        *   [llm.py](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/llm.py): Integration layer for the Google GenAI SDK client, including context prompting templates.
        *   [db.py](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/db.py): Database connection layer setting up the SQLAlchemy engine and SQLite session scope.
        *   [models.py](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/models.py): Defines the SQLAlchemy Object Relational Models (ORM) representing database entities.
        *   [schema.py](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/schema.py): Database reset, table creation, and seed data initialization script.
        *   [validator.py](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/validator.py): Simplified safety validator allowing write statements for the playground sandbox.
        *   `requirements.txt`: List of Python backend library dependencies.
    *   [frontend/](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/frontend) (Next.js Application)
        *   [app/](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/frontend/app)
            *   [page.tsx](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/frontend/app/page.tsx): Main dashboard managing state, API networking, tab switches, and layout blocks.
            *   [components/](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/frontend/app/components)
                *   [QueryInput.tsx](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/frontend/app/components/QueryInput.tsx): Interactive input box that captures natural language and submits the generate actions.
                *   [SQLDisplay.tsx](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/frontend/app/components/SQLDisplay.tsx): Syntax box that displays AI generated SQL and exposes the query explanation trigger.
                *   [ResultsTable.tsx](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/frontend/app/components/ResultsTable.tsx): Renders database records in a responsive grid and houses the interactive double-click inline editor.
                *   [DBExplorer.tsx](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/frontend/app/components/DBExplorer.tsx): Management interface to select between tables and commit inline updates.

---

## 🔄 Core Operations & Mechanisms

### 1. Ephemeral Database Lifecycle
To ensure the sandbox remains pristine, every time the frontend application mounts in the browser (e.g. during initial load or manual refresh), [Home](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/frontend/app/page.tsx#L12) executes an asynchronous call to `/reset` in [page.tsx:L28-32](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/frontend/app/page.tsx#L28-L32):
*   This triggers [reset_database](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/main.py#L113) in the backend.
*   The backend calls [init_db](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/schema.py#L4) which drops `sql_app.db` completely and builds new tables based on the SQLAlchemy definitions.
*   Finally, it feeds default user accounts, catalog products, and initial orders into the system.

### 2. Natural Language to SQL
When a user submits a natural language question (e.g., *"Sort customers according to their spendings, increasing order"*):
1.  The frontend makes a POST request to `/query` handled by [process_query](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/main.py#L35).
2.  The backend calls [generate_sql](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/llm.py#L34).
3.  The request passes through prompt context containing the database schemas for:
    *   [User](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/models.py#L6): `id`, `name`, `email`
    *   [Product](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/models.py#L13): `id`, `name`, `price`
    *   [Order](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/models.py#L20): `id`, `user_id`, `product_id`, `quantity`, `total_amount`, `created_at`
4.  Gemini uses the `gemini-2.5-flash-lite` model to return a raw SQLite command.
5.  The generated query is checked by [is_safe_sql](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/validator.py#L1).
6.  If the query is a `SELECT` statement, it runs instantly, retrieving data which returns back to the client.

### 3. AI Query Explanation
By clicking the "Explain Query" action next to the generated SQL block:
*   The frontend initiates a request to `/explain` routed to [explain_query](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/main.py#L68).
*   The backend forwards the SQL to [explain_sql](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/llm.py#L69).
*   Gemini inspects the SQL syntax, the active columns, constraints, and summarizes the functional goal (e.g. summarizing a JOIN to compute total spending per customer) in a clear, concise bulleted breakdown.

### 4. Raw Executions & Inline Explorer Updates
*   **Write Queries**: If Gemini generates write operations like `UPDATE`, `INSERT`, or `DELETE`, they do not execute automatically. A distinct warning button **"Apply to Database"** appears. Clicking it sends a `/execute` POST request to [execute_raw_sql](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/backend/main.py#L91), which commits changes to the database.
*   **Explorer Double-Click Editing**: When viewing the **Database Explorer** tab, clicking on any data cell opens an input box. Modifying the text and pressing **Enter** fires a callback to `handleCellEdit` in [DBExplorer.tsx:L33-64](file:///c:/Users/User/OneDrive/Desktop/Projects/QueryMind/querymind/frontend/app/components/DBExplorer.tsx#L33-L64).
    *   It dynamically issues an `UPDATE [table] SET [column] = '[value]' WHERE id = [row_id]` string.
    *   The SQL statement is transmitted to `/execute` and applied to the database, maintaining full reactivity.

---

## 🗄️ Database Entity Schema

The sandbox database consists of three relational tables:

```mermaid
erDiagram
    users {
        int id PK
        string name
        string email
    }
    products {
        int id PK
        string name
        float price
    }
    orders {
        int id PK
        int user_id FK
        int product_id FK
        int quantity
        float total_amount
        datetime created_at
    }
    users ||--o{ orders : "places"
    products ||--o{ orders : "contains"
```

---

## ⚙️ Setup & Local Installation

Follow these steps to run both the FastAPI backend and Next.js frontend in your local development environment:

### 1. Clone & Set Environment variables
In `backend/.env`:
```env
GEMINI_API_KEY=your_gemini_api_key_here
```

In `frontend/.env.local`:
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### 2. Set Up the Backend
1. Open a terminal and navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Create a virtual environment and activate it:
   ```bash
   python -m venv venv
   # On Windows:
   .\venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Spin up the FastAPI server:
   ```bash
   python main.py
   ```
   *The backend will boot up at `http://localhost:8000`.*

### 3. Frontend Setup
1. `cd frontend`
2. `npm install`
3. Create `.env.local`: `NEXT_PUBLIC_API_URL=http://localhost:8000`
4. `npm run dev` (Starts at `http://localhost:3000`)

## 🗄️ Database Schema
- `users`: id, name, email
- `products`: id, name, price
- `orders`: id, user_id, product_id, quantity, total_amount, created_at

## ⚠️ Note on Safety
This is a **Playground App**. The validator is configured to allow all queries (including UPDATE/DELETE) to facilitate learning. In a production environment with real data, more restrictive rules should be applied.
