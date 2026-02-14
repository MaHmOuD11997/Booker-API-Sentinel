# 🛡️ Booker-API-Sentinel
### *Advanced API Automation Framework using Postman & Newman*

![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-Run-green?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow?style=for-the-badge&logo=javascript&logoColor=white)

## 🚀 Overview
**Booker-API-Sentinel** is a robust API testing framework designed to validate the [Restful Booker API](https://restful-booker.herokuapp.com/). 

This project goes beyond simple status checks; it implements a full **End-to-End (E2E)** testing cycle with **dynamic data chaining**, **JSON Schema validation**, and **automated HTML reporting**.

## 🧪 Features & Scenarios
- **End-to-End Testing:** Simulates a real user journey:
  1.  🔐 **Auth:** Generates a dynamic token.
  2.  📅 **Create Booking:** Creates a new reservation.
  3.  🔍 **Get Details:** Validates the saved data.
  4.  ✏️ **Update:** Modifies booking details.
  5.  ✅ **Verify Update:** Ensures changes are persisted.
  6.  🗑️ **Delete:** Cleans up data.
- **Dynamic Data Chaining:** Automatically extracts `token` and `bookingid` from responses and passes them to subsequent requests using Environment Variables.
- **Advanced Assertions:**
  - **JSON Schema Validation:** Ensures API contract integrity.
  - **Business Logic Checks:** Verifies data consistency.
  - **Status Code & Response Time:** Performance monitoring.
- **Reporting:** Generates detailed HTML reports using `newman-reporter-htmlextra`.

## 🛠️ Tech Stack
* **Tool:** Postman
* **CLI Runner:** Newman
* **Language:** JavaScript
* **Reporting:** Newman HTML Extra

## ⚙️ Prerequisites
1.  **Node.js** (Required for Newman).
2.  **Newman** installed globally:
    ```bash
    npm install -g newman
    npm install -g newman-reporter-htmlextra
    ```

## 🏃‍♂️ How to Run
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR-USERNAME/Booker-API-Sentinel.git](https://github.com/YOUR-USERNAME/Booker-API-Sentinel.git)
    ```
2.  **Navigate to the project directory.**
3.  **Run the tests using Newman:**
    ```bash
    newman run Booker-API-Sentinel.postman_collection.json -e Env.json -r htmlextra
    ```
4.  **View the Report:**
    Check the `newman/` folder for the generated HTML report.

## 📊 Test Results Preview
*(Add a screenshot of your HTML report here)*
<img width="1373" height="727" alt="Screenshot 2026-02-14 223554" src="https://github.com/user-attachments/assets/da66a9bb-c578-4d4f-8512-4ed3b422dadb" />
<img width="1397" height="842" alt="Screenshot 2026-02-14 223616" src="https://github.com/user-attachments/assets/dae84337-3e89-4b1a-a2a5-4056a39ac38a" />

---

Developed by **[Your Name]** *Quality Assurance Engineer*
