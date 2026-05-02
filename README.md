# 🚀 API Testing Mastery — End-to-End Testing Framework

## 🟢 Overview

> **End-to-End API Testing Framework with Automation, Mocking, and CI**

This project demonstrates a **production-ready API testing approach** using:

* Postman
* Newman
* JavaScript-based API automation (Mocha + Axios)
* API mocking strategies
* WebdriverIO integration
* GitHub Actions for CI

---

## 🟢 Architecture

```
UI Tests → API Layer → Mock / Real API → CI Pipeline
```

This structure enables:

* Independent API validation
* Deterministic UI testing using mocks
* Full end-to-end verification
* Automated execution in CI

---

## 🧪 Key Features

* ✅ Full CRUD API test coverage
* ✅ Dynamic data handling (no hardcoded IDs)
* ✅ Strong assertions (status, schema, data integrity)
* ✅ Negative testing strategy (invalid inputs, auth failures)
* ✅ CLI execution with Newman
* ✅ CI pipeline for automated test runs
* ✅ Mocking support for isolated testing

---

## ⚙️ Getting Started

### 1. Install dependencies

```bash
npm install
```

---

### 2. Run Postman tests (CLI)

```bash
npm run test:postman
```

---

### 3. Run API automation tests (JS)

```bash
npm run test:api
```

---

### 4. Run full test suite

```bash
npm run test:all
```

---

## 📁 Project Structure

```
api-testing-mastery/
│
├── postman/          # API collections & environments
├── automation/       # JS-based API tests
├── mocks/            # Mock servers / responses
├── ui-tests/         # WebdriverIO tests
├── roadmap/          # Learning roadmap
├── docs/             # Test strategy & architecture
├── .github/workflows # CI pipeline
```

---

## 📚 Learning Roadmap

Want to learn how this was built step by step?

👉 See the full learning roadmap here → `/roadmap/30-day-challenge.md`

---

## 🎯 What This Project Demonstrates

This project showcases the ability to:

* Design and structure scalable API test suites
* Automate API testing using both tools and code
* Isolate dependencies with API mocking
* Integrate API and UI testing layers
* Run tests in CI/CD pipelines

---

## 🚀 Future Improvements

* Contract testing integration
* Performance testing layer
* Advanced mock server (Node.js)
* Test reporting dashboard

---

## 👩‍💻 Author

Patricia Ramos
Fullstack Developer → Automation tester / SDET in progress

---
