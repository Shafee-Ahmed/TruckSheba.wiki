# Unit Testing Documentation (Jest)

*Jump to bottom*

---

## Author:
**Sadat Rahin (SR)**  

Unit testing ensures that individual components or functions of the **TruckSheba** web application work as intended.  
For JavaScript-based projects like ours, we use the **Jest** framework — a fast, reliable, and industry-standard testing tool for React/Next.js and Node.js applications.

---

## Benefits

-  Early bug detection before integration.  
-  Ensures code stability after updates.  
-  Increases confidence during refactoring.  
-  Automates regression testing.  
-  Improves code readability and maintainability.  

---

## ⚙️ Setup Instructions

To set up Jest for TruckSheba, follow these steps:

```bash
# Step 1: Install Jest globally or locally in your project
npm install --save-dev jest

# Step 2: Configure Jest
# Add this in package.json under "scripts"
"scripts": {
  "test": "jest"
}
