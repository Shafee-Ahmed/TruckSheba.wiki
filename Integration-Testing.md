# Integration Testing Documentation

**Project:** TruckSheba  
**Testing Type:** Integration Testing  
**Author:** Sadat Rahin  
**Date:** November 2025  

---

## Overview
Integration Testing verifies that different modules of the TruckSheba project work correctly when combined.  
Here, we test how the **User Service** and **Order Service** interact to create a valid booking order.

---

## Objective
To ensure that:
- Data flows correctly between multiple modules.  
- Dependent functions (e.g., `getUser()` and `createOrder()`) interact properly.  
- System behaves correctly for both valid and invalid input cases.

---

## Tools & Environment
| Tool | Purpose |
|------|----------|
| **Jest** | Testing framework |
| **Node.js** | Runtime environment |
| **VS Code** | Development and testing environment |

---

## Folder Structure

```plaintext
Integration Testing/
│
├── package.json
├── integration.test.js
├── src/
│   ├── userService.js
│   └── orderService.js
```


<img width="236" height="226" alt="image" src="https://github.com/user-attachments/assets/adfc631c-4ee7-449c-aff1-6b78a78b8715" />


## Step 1: Initialize the Project

Create a new folder for integration testing and run the following commands:

```
npm init -y
npm install --save-dev jest
```
Then, update your package.json file as follows:
```
{
  "name": "integration-testing",
  "version": "1.0.0",
  "description": "Integration testing example for TruckSheba",
  "type": "module",
  "scripts": {
    "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js"
  },
  "devDependencies": {
    "jest": "^30.2.0"
  }
}
```
<img width="816" height="336" alt="image" src="https://github.com/user-attachments/assets/a9303958-fa37-4a4c-9942-6d0b064edbed" />
