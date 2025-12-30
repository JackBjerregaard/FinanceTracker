# Actual MVP: Personal Finance App for Part-Time Workers

## Core Problem

Students and part-time workers often have **irregular income** from shifts, stipends, and side jobs. Most existing budgeting apps assume a fixed monthly income, which does not reflect this reality and results in rigid and unrealistic budgets.

The goal of this MVP is to provide **flexible budgeting** that adapts to fluctuating income and supports real-world financial decision-making.

---

## MVP Scope and Philosophy

This MVP is intentionally **focused and practical**. It prioritizes:
- Accurate tracking of irregular income  
- Clear separation of fixed, weekly, and flexible expenses  
- A single, actionable decision metric: **“Safe to spend”**

Any feature that does not directly support these goals is considered out of scope.

---

## MVP Features

### 1. Income Tracking

Income is treated as dynamic and multi-source.

**Features:**
- Quick shift logger  
  - Date  
  - Start and end time  
  - Automatic pay calculation based on an hourly rate  
- Wage profiles  
  - User-defined employer and hourly wage  
- Manual income entry  
  - Support for stipends and one-off payments  
- Monthly income overview  
  - Aggregated view of all income sources

---

### 2. Budget Categories

Budgets are structured to match how users typically reason about expenses.

**Category Types:**

- **Fixed Monthly Costs**
  - Recurring obligations (e.g., rent, subscriptions)

- **Weekly Recurring Budgets**
  - Regular variable expenses (e.g., food, transport)

- **Flexible Categories**
  - Discretionary spending with no strict schedule

**Additional Features:**
- Savings goal definition  
  - User-defined target amount and source

---

### 3. Expense Tracking

Spending is quick to log and immediately reflected in budgets.

**Features:**
- Fast expense entry  
  - Amount  
  - Category  
  - Date  
- Category-level tracking showing:
  - Planned  
  - Spent  
  - Remaining  

This allows users to see the impact of spending in real time.

---

### 4. Dashboard

The dashboard acts as the primary decision-making screen.

**Displays:**
- Total income for the current month (all sources)
- Budget status per category (planned vs spent vs remaining)
- **“Safe to spend” value** (primary metric)

#### Safe to Spend Calculation

```text
Total income
– Fixed monthly costs
– Savings goal
– Committed weekly budgets
= Available to spend now
```text

