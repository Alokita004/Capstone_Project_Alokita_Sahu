SDET Capstone Project – Automation Framework
📌 Project Overview

This project is a Selenium + Pytest based automation framework developed as part of an SDET Capstone Project.

The framework follows the Page Object Model (POM) design pattern to ensure scalability, maintainability, and clean separation of concerns.

It automates functional test scenarios and generates structured HTML test reports.

🏗️ Tech Stack

Python

Selenium WebDriver

Pytest

Pytest-HTML (for reporting)

Page Object Model (POM)

Git & GitHub
📂 Project Structure
SDET_CAPSTONE_PROJECT_ALOKITA/
│
├── pages/                      # Page Object Model classes
│   └── themes_page.py
│
├── tests/                      # Test cases
│   └── test_themes.py
│
├── conftest.py                 # Fixtures (WebDriver setup & teardown)
├── pytest.ini                  # Pytest configuration
├── requirements.txt            # Project dependencies
├── README.md                   # Project documentation
└── .gitignore                  # Ignored files
