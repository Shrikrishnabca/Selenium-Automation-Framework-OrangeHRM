# OrangeHRM Automation Framework

Automation testing framework developed using Python, Selenium, and Pytest for automating OrangeHRM web application.

---

# Tech Stack

- Python
- Selenium WebDriver
- Pytest
- Pytest HTML Reports
- Allure Reports
- WebDriver Manager
- OpenPyXL

---

# Project Structure

```plaintext
OrangeHRM/
│
├── config/
│   └── config.py
│
├── data/
│   └── test_data.json
│
├── locators/
│   └── login_page.py
│
├── pages/
│   └── login_page.py
│
├── tests/
│   ├── base_test.py
│   └── test_login.py
│
├── utils/
│
├── reports/
│
├── logs/
│
├── requirements.txt
├── pyproject.toml
└── README.md
```

---

# Features

- Page Object Model (POM) Design Pattern
- Reusable Utilities
- HTML Reporting
- Allure Reporting
- Screenshot Capture on Failure
- Cross Browser Support
- Parallel Execution Support
- Data Driven Testing
- Logging Support
- CI/CD Ready Framework

---

# Installation

## Clone Repository

```bash
git clone <repository_url>
```

## Navigate to Project

```bash
cd Selenium-Automation-Framework-OrangeHRM
```

## Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Mac/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

---

# Install Dependencies

Using requirements.txt:

```bash
pip install -r requirements.txt
```

OR using pyproject.toml:

```bash
pip install -e .
```

---

# Run Test Cases

## Run All Tests

```bash
pytest
```

## Run Specific Test

```bash
pytest Tests/test_login.py
```

## Run Smoke Tests

```bash
pytest -m smoke
```

## Run Regression Tests

```bash
pytest -m regression
```

---

# Generate HTML Report

Reports will be generated automatically inside:

```plaintext
Reports/
```

---

# Generate Allure Report

## Execute Tests

```bash
pytest --alluredir=allure-results
```

## Generate Report

```bash
allure serve allure-results
```

---

# Pytest Markers

| Marker | Description |
|---|---|
| smoke | Smoke test suite |
| sanity | Sanity test suite |
| regression | Regression suite |
| login | Login module tests |
| pim | PIM module tests |
| admin | Admin module tests |

---

# Coding Standards

- Follow PEP8 guidelines
- Use meaningful method names
- Use Page Object Model
- Maintain reusable utilities
- Keep locators centralized

---

# Naming Conventions

## Test Files

```plaintext
test_<module>.py
```

Example:

```plaintext
test_login.py
```

## Page Files

```plaintext
login_page.py
```

## Classes

```plaintext
LoginPage
```

## Test Methods

```plaintext
test_valid_login()
```

---

# Git Branch Naming Convention

```plaintext
feature/<feature-name>
bugfix/<issue-name>
chore/<task-name>
refactor/<module-name>
```

Examples:

```plaintext
feature/login-module
feature/framework-bootstrap
bugfix/login-locator-fix
```

---

# Best Practices

- Avoid hardcoded waits
- Use explicit waits
- Keep tests independent
- Maintain reusable methods
- Use proper assertions
- Capture screenshots on failures

---

# Future Enhancements

- Jenkins CI/CD Integration
- Docker Support
- Parallel Execution
- API Testing Integration
- Database Validation
- Cloud Execution
- Cross Browser Grid Execution

---

# Author

Shri Krishan H H

---

# License

This project is intended for learning and automation practice purposes.