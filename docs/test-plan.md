# ParaBank Test Plan

**Application Under Test:** https://parabank.parasoft.com/  
**Tool:** Playwright MCP Server  
**Date:** April 7, 2026

---

## 1. Scope

End-to-end UI tests covering the core banking features of the ParaBank demo application. The goal is to validate critical user journeys using Playwright via the MCP server.

---

## 2. Test Environment

| Item | Value |
|---|---|
| Base URL | https://parabank.parasoft.com/parabank |
| Browser | Chromium (default) |
| Test credentials | Created fresh per run via registration |
| MCP Server | `@playwright/mcp@latest` via `npx` |

---

## 3. Test Areas

### 3.1 User Registration

| # | Scenario | Expected Result |
|---|---|---|
| R-01 | Register with all valid fields | Account created, redirected to account overview |
| R-02 | Submit with missing required fields | Inline validation errors displayed |
| R-03 | Register with an already-taken username | Error message: username already exists |
| R-04 | Passwords do not match | Validation error on Confirm field |

**Fields:** First Name, Last Name, Address, City, State, Zip Code, Phone #, SSN, Username, Password, Confirm

---

### 3.2 Authentication

| # | Scenario | Expected Result |
|---|---|---|
| A-01 | Login with valid credentials | Redirected to Account Overview page |
| A-02 | Login with invalid password | Error: "The username and password could not be verified." |
| A-03 | Login with empty fields | Form validation prevents submission |
| A-04 | Logout after login | Session terminated, redirected to home page |
| A-05 | Forgot login info — lookup by name + SSN | Credentials displayed or reset link sent |

---

### 3.3 Account Overview

| # | Scenario | Expected Result |
|---|---|---|
| O-01 | View account overview after login | One or more accounts listed with balances |
| O-02 | Click on an account number | Account activity page loads for that account |

---

### 3.4 Open New Account

| # | Scenario | Expected Result |
|---|---|---|
| N-01 | Open a new Checking account | New account number shown, account appears in overview |
| N-02 | Open a new Savings account | New account number shown, account appears in overview |
| N-03 | Open account with insufficient funds in source account | Appropriate error or denial message shown |

---

### 3.5 Transfer Funds

| # | Scenario | Expected Result |
|---|---|---|
| T-01 | Transfer valid amount between own accounts | Success message, balances updated |
| T-02 | Transfer with amount of 0 | Validation error displayed |
| T-03 | Transfer amount exceeding account balance | Error or overdraft message displayed |
| T-04 | Transfer to the same account | Error or warning displayed |

---

### 3.6 Bill Pay

| # | Scenario | Expected Result |
|---|---|---|
| B-01 | Pay a bill with all valid fields | "Bill Payment Complete" confirmation shown |
| B-02 | Submit with missing payee name | Validation error displayed |
| B-03 | Submit with non-numeric amount | Validation error displayed |
| B-04 | Verify payment appears in account transaction history | Transaction record present with correct amount |

**Required Fields:** Payee Name, Address, City, State, Zip Code, Phone, Account Number, Verify Account, Amount, From Account

---

### 3.7 Account Activity & Transaction Search

| # | Scenario | Expected Result |
|---|---|---|
| AC-01 | View all transactions for an account | Transaction list displayed with date, description, amount |
| AC-02 | Search transactions by transaction ID | Matching transaction returned |
| AC-03 | Search transactions by date range | Filtered transaction list returned |
| AC-04 | Search transactions by amount | Transactions matching the amount returned |
| AC-05 | Search with no matching results | "No transactions found" message shown |

---

### 3.8 Update Profile

| # | Scenario | Expected Result |
|---|---|---|
| UP-01 | Update address and phone number | "Profile Updated" confirmation shown |
| UP-02 | Submit with empty required fields | Validation errors displayed |

---

### 3.9 Request Loan

| # | Scenario | Expected Result |
|---|---|---|
| L-01 | Request a loan with sufficient down payment | Loan approved, new loan account opened |
| L-02 | Request a loan with zero down payment | Loan denied or error returned |
| L-03 | Request a loan with invalid (non-numeric) amount | Validation error displayed |

---

## 4. Out of Scope

- SOAP / REST API service testing (covered by separate API tests if needed)
- Admin page (`/parabank/admin.htm`) configuration changes
- Performance and load testing
- Cross-browser testing (covered by separate matrix test runs)

---

## 5. Test Data Strategy

- Each test run registers a **unique user** (timestamped username) to avoid state collisions.
- Account numbers are captured dynamically after registration / account creation steps.
- The `cleanDB` / `initializeDB` admin endpoints may be used in `beforeAll` / `afterAll` hooks to reset state if needed.

---

## 6. Entry & Exit Criteria

**Entry Criteria**
- ParaBank application is reachable at the base URL.
- Playwright MCP server is running and connected.

**Exit Criteria**
- All P1 (critical path) test cases pass with no failures.
- No unhandled errors in the Playwright trace output.

---

## 7. Test Execution Order

1. Registration (R-01 must pass before any authenticated tests run)
2. Authentication (A-01 must pass before downstream tests)
3. Account Overview
4. Open New Account
5. Transfer Funds
6. Bill Pay
7. Account Activity & Transaction Search
8. Update Profile
9. Request Loan
