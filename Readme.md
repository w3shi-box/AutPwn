# 🔒 Secure Code Practice: Input Handling

## 🧐 Concept Focus: Input Validation & Sanitization

This repository is a practical demonstration of **Input Validation** and **Input Sanitization**, two crucial practices for preventing many common vulnerabilities, such as **Cross-Site Scripting (XSS)** and **SQL Injection**.

---

## 🛑 Input Validation

**Validation** is the process of checking if user input meets the application's *expectations* **before** it is processed.

* **What it does:** It answers the question, "Is this input *correct* for its intended purpose?"
* **Examples:**
    * Checking that an age field contains only **numbers** and is within a reasonable range (e.g., 1 to 120).
    * Checking that an email field **matches the required email format** (e.g., `user@domain.com`).
    * Checking that a password field is at least **8 characters long**.

If the input is invalid, it should be **rejected** immediately.
