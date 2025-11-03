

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


