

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

## Setup Instructions
To set up Jest for TruckSheba, follow these steps:

```bash
# Step 1: Install Jest globally or locally in your project
npm install --save-dev jest

# Step 2: Configure Jest
# Add this in package.json under "scripts"
"scripts": {
  "test": "jest"
}

```

To run all tests:
```bash
npm test
```

## Example Component to Test

Here’s a simple tripService.js file from TruckSheba that calculates trip fares.

<img width="816" height="404" alt="image" src="https://github.com/user-attachments/assets/768a608d-b722-4651-9439-63dabff7c062" />


## Writing the Test File
Now we’ll create a file called tripService.test.js to test the function above.

<img width="654" height="843" alt="image" src="https://github.com/user-attachments/assets/71412c45-4c88-4da5-9d11-56e181d8dc7f" />


## Example Output (in Terminal)
When you run npm test, Jest displays this output:
<img width="1092" height="901" alt="image" src="https://github.com/user-attachments/assets/4e229dd4-171a-4026-89f2-9978e2289bf8" />

## Adding Tests for a Class
You can also test a class, such as the Truck model in our system.
<img width="537" height="463" alt="image" src="https://github.com/user-attachments/assets/9c6dd58f-595f-4ed4-9e6f-e6be5952ab84" />


<img width="665" height="406" alt="image" src="https://github.com/user-attachments/assets/2a8379a8-4e20-4e86-8a11-0783851a2fa7" />


<img width="1095" height="239" alt="image" src="https://github.com/user-attachments/assets/a7b63087-23d0-406f-b129-00bd7f4eb39d" />


You have to add documentation for each test file and its test cases. You can find how to add documentation for test file from [here](https://github.com/Shafee-Ahmed/TruckSheba/wiki/Documentation-Tool-:-JSDoc)

## Video Link
[Click Here](https://www.youtube.com/watch?v=x6NUZ8dc9Qg)


## Jest Official Website
[Click Here](https://jestjs.io/)