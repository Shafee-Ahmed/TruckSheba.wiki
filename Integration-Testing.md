# Integration Testing Documentation

**Project:** TruckSheba  
**Testing Type:** Integration Testing  
**Author:** Sadat Rahin  
**Date:** November 2025  

---

## Overview
Integration Testing verifies that different modules of the TruckSheba project work correctly when combined.  
Here, we test an example showing how the **User Service** and **Order Service** interact to create a valid booking order.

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

## Major Jest Tags and Their Uses
Jest uses special functions (similar to tags in JUnit) to organize, run, and manage tests efficiently.



| **Tag / Function** | **Purpose** | **Example Usage** |
|---------------------|-------------|-------------------|
| `describe()` | Groups related tests together, helping organize large test suites. | ```js\ndescribe('User Module Tests', () => { ... });\n``` |
| `test()` / `it()` | Defines an individual test case. Both work the same way. | ```js\ntest('should return correct user', () => { ... });\n``` |
| `beforeAll()` | Runs **once before all tests** in a `describe()` block. Useful for setup like connecting to a database. | ```js\nbeforeAll(() => connectToDB());\n``` |
| `afterAll()` | Runs **once after all tests** finish. Used for cleanup tasks like closing connections. | ```js\nafterAll(() => closeDB());\n``` |
| `beforeEach()` | Runs **before every test case**. Good for resetting test data or initializing variables. | ```js\nbeforeEach(() => resetMockData());\n``` |
| `afterEach()` | Runs **after every test case**. Used for cleanup after each test. | ```js\nafterEach(() => clearTestCache());\n``` |
| `expect()` | Used to **assert** conditions in tests. It compares actual vs. expected results. | ```js\nexpect(sum(2, 3)).toBe(5);\n``` |
| `jest.fn()` | Creates a **mock function** for testing without real implementation. | ```js\nconst mockFn = jest.fn();\n``` |
| `jest.mock()` | Mocks entire modules (e.g., APIs or files) to isolate tests. | ```js\njest.mock('./apiService.js');\n``` |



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

## Step 2: Create the Source Files

src/userService.js
```
// src/userService.js

export function getUser(userId) {
  const users = [
    { id: 1, name: "Sadat Rahin" },
    { id: 2, name: "Shafee Ahmed" },
  ];
  return users.find(u => u.id === userId) || null;
}
```
<img width="623" height="265" alt="image" src="https://github.com/user-attachments/assets/a0b2ca84-add3-4f09-94ed-971dddbc3518" />

src/orderService.js
```
// src/orderService.js

import { getUser } from "./userService.js";

export function createOrder(userId, orderDetails) {
  const user = getUser(userId);
  if (!user) {
    throw new Error("User not found");
  }

  return {
    orderId: Math.floor(Math.random() * 1000),
    user,
    details: orderDetails,
    status: "Created"
  };
}

```
<img width="615" height="431" alt="image" src="https://github.com/user-attachments/assets/cd11eb19-9f53-4837-8dd3-60ea4c9df301" />

## Step 3: Write the Integration Test
integration.test.js
```
// integration.test.js
import { createOrder } from "./src/orderService.js";

describe("Integration Testing - Order Creation", () => {
  test("should successfully create order for valid user", () => {
    const order = createOrder(1, { item: "Truck Booking", amount: 1500 });
    expect(order.user.name).toBe("Sadat Rahin");
    expect(order.status).toBe("Created");
  });

  test("should fail for invalid user", () => {
    expect(() => createOrder(99, { item: "Invalid Booking" }))
      .toThrow("User not found");
  });
});

```

<img width="836" height="405" alt="image" src="https://github.com/user-attachments/assets/4679eb43-d48c-4f7d-9ca0-bdd391693403" />


## Step 4: Run the Test

Use the command:
```
npm test
```
If successful, you should see output similar to this:
<img width="1152" height="406" alt="image" src="https://github.com/user-attachments/assets/81ea73f9-6ecd-47ab-8f04-db20ee6fd393" />

## Conclusion

Integration Testing confirms that the User Service and Order Service modules in TruckSheba interact seamlessly.
It validates that inter-module data flow works correctly and ensures the system responds appropriately to both valid and invalid inputs.


## References

[Jest Official Documentation](https://jestjs.io/)

[MDN: ES6 Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)

[TruckSheba GitHub Repository](https://github.com/Shafee-Ahmed/TruckSheba)
