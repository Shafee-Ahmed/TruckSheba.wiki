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
