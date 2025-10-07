# TruckSheba JavaScript Coding Standards

(Based on Airbnb JavaScript Style Guide, customized for TruckSheba project)

## 1. Naming Conventions

- Variables & Functions: camelCase → truckId, calculateFare.
- Classes & Components: PascalCase → UserProfile, TripController.
- Constants: UPPER_SNAKE_CASE → MAX_LOAD_CAPACITY.
- Booleans: Prefix with is, has, can, should → isAvailable, hasDriver.
- Collections: Use plural names → trucks, driversList.
- Files: Use kebab-case → trip-service.js, truck-model.js.
- Modules & Folders: Organize by feature, not type.

**Correct:**

```js
const truckId = 123;
class UserProfile {}
const MAX_LOAD_CAPACITY = 1000;
```

**Incorrect:**

```js
const Truck_Id = 123;
class user_profile {}
const MaxLoadCapacity = 1000;
```

## 2. Indentation

- 2 spaces per indentation level (no tabs).
- Nested blocks must align consistently.

**Correct:**

```js
if (truck.isAvailable()) {
  trips.push({
    truckId: truck.id,
    capacity: truck.capacity,
  });
}
```

**Incorrect:**

```js
if (truck.isAvailable()) {
trips.push({truckId: truck.id,capacity:truck.capacity});
}
```

## 3. Maximum Line Length

- Limit lines to 100 characters.
- Break long statements across lines with indentation.

**Correct:**

```js
const truckInfo = trucks
  .filter(truck => truck.capacity > 10)
  .map(truck => `Truck ${truck.id} has capacity ${truck.capacity}`);
```

**Incorrect:**

```js
const truckInfo = trucks.filter(truck => truck.capacity > 10).map(truck => `Truck ${truck.id} has capacity ${truck.capacity}`);
```

## 4. Blank Lines

- 2 blank lines before top-level function/class definitions.
- 1 blank line between methods inside a class.
- Use blank lines to group logical code blocks.

**Correct:**

```js
function startTrip() {
  initializeTrip();

  // Assign truck
  assignTruck();

  // Notify driver
  notifyDriver();
}
```

**Incorrect:**

```js
function startTrip() {
  initializeTrip();
  assignTruck();
  notifyDriver();
}
```

## 5. Whitespace Rules

- One space after commas and around operators.
- No spaces inside parentheses/brackets/braces.
- No trailing spaces.

**Correct:**

```js
const trucks = [1, 2, 3];
const sum = a + b;
```

**Incorrect:**

```js
const trucks = [1,2 ,3 ];
const sum = a+b;
```

## 6. Variables & Constants

- Use const for values that never change.
- Use let for reassignable variables.
- Never use var.
- Declare variables close to usage.

**Correct:**

```js
const MAX_DISTANCE = 500;
let availableTrucks = [];
```

**Incorrect:**

```js
var trucks = [];
```

## 7. Functions

- Default: use the function keyword for clarity and readability.
- Use arrow functions only for short inline callbacks (e.g., inside map, filter).
- Keep functions small and focused on a single task.
- Use default parameters instead of ||.

**Correct:**

```js
// Clear and readable function declaration
function getTruckStatus(isAvailable = true) {
  return isAvailable ? "Available" : "Unavailable";
}

// Recursive function works best with function keyword
function factorial(n = 1) {
  if (n < 1) return 1;
  return n * factorial(n - 1);
}

// Arrow only when needed for short callbacks
const ids = trucks.map(function (truck) {
  return truck.id;
});
```

**Incorrect:**

```js
// Overusing arrow functions for main logic (less clear)
const getTruckStatus = (isAvailable) => (
  return isAvailable ? "Available" : "Unavailable";
);

// Not using default parameter
function factorial(n) {
  if (n < 1 ? 1 : n * factorial(n - 1);
}

// Using var in functions (bad practice)
function oldStyle() {
  var total = 0;
  return total;
}
```

## 8. Classes & Objects

- Use ES6 class syntax.
- Class names in PascalCase.
- Methods in camelCase.
- Prefer immutability and avoid deep nesting.

**Correct:**

```js
class Truck {
  #capacity;

  constructor(id, capacity) {
    this.id = id;
    this.#capacity = capacity;
  }

  getCapacity() {
    return this.#capacity;
  }
}
```

**Incorrect:**

```js
function Truck(id, capacity) {
  this.id = id;
  this.capacity = capacity;
}
```

## 9. Imports & Exports

- Always use ES6 import/export.
- Group imports: built-ins → external libs → internal modules.
- Prefer named exports over default exports.

**Correct:**

```js
import fs from 'fs';
import express from 'express';
import { calculateFare } from '../utils/fare';
```

**Incorrect:**

```js
const fs = require('fs');
const fare = require('../utils/fare');
```

## 10. Error Handling

- Wrap async code in try/catch.
- Always handle rejected promises.

**Correct:**

```js
try {
  const trip = await TripService.createTrip(data);
} catch (error) {
  console.error('Failed to create trip', error);
}
```

**Incorrect:**

```js
const trip = TripService.createTrip(data)
  .then(result => console.log(result));
```

## 11. Documentation Strings

- Use JSDoc for public functions, classes, and methods.
- One-line docstrings close on the same line.

**Correct:**

```js
/**
 * Creates a trip for a given truck.
 * @param {string} truckId - The truck ID.
 * @param {object} tripData - Trip details.
 * @returns {Promise<object>} The created trip object.
 */
async function createTrip(truckId, tripData) {
  // Implementation
}
```

**Incorrect:**

```js
// This creates a trip
function createTrip(truckId, tripData) {}
```

## 12. Comments

- Explain why, not what.
- Keep comments updated.
- Use // for inline, /** */ for blocks.
- Don’t commit commented-out code.

**Correct:**

```js
// Check availability before assigning a truck
if (!truck.isAvailable) {
  throw new Error('Truck not available');
}
```

**Incorrect:**

```js
// assign truck
if (!truck.isAvailable) {
  throw new Error('Truck not available');
}
// truck assigned
```

## 13. Access Modifiers

- Public by default.
- Use # for private fields (ES2022).
- Use _ only if private fields not supported.

**Correct:**

```js
class Driver {
  #licenseNumber;

  constructor(name, licenseNumber) {
    this.name = name;
    this.#licenseNumber = licenseNumber;
  }
}
```

**Incorrect:**

```js
class Driver {
  constructor(name, licenseNumber) {
    this._name = name;
    this._licenseNumber = licenseNumber;
  }
}
```

## 14. Best Practices

- Use === and !==.
- Use async/await instead of .then().
- Return early to avoid deep nesting.
- Write unit tests for business logic.
- Prefer immutability with spread operators.

**Correct:**

```js
if (!truck.isAvailable) return;
const newTrucks = [...trucks, truck];
```

**Incorrect:**

```js
if (truck.isAvailable) {
  // doSomething
} else {
  return false;
}
```

## 15. Others

- Semicolons – Project requires semicolons, always.
- Trailing Commas – In multi-line objects/arrays, trailing comma is required.
- Equality – Always prefer === and !==.
- React/JSX Rules (since TruckSheba uses Next.js):
  - One component per file.
  - Use JSX, not React.createElement.
  - Component names in PascalCase.

**Correct:**

```js
function TruckCard({ truck }) {
  return <div>{truck.name}</div>;
}
```

**Incorrect:**

```js
const TruckCard = (truck) => React.createElement("div", null, truck.name);
```

## References

- Airbnb JavaScript Style Guide
- ESLint + Prettier Recommended Configurations