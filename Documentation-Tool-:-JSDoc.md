# JSDoc Documentation

**Author:** Shadman Shakib Shaan, Sadat Rahin, Shafee Ahmed, Ibnul Labib, Usama Nafiue<br> 
**Logo:** ![JSDoc Logo](https://velog.velcdn.com/images/boyon99/post/895c88d1-73cf-4df3-9437-d7f8fa66798b/image.jpg)
**Logo:** <img src="https://velog.velcdn.com/images/boyon99/post/895c88d1-73cf-4df3-9437-d7f8fa66798b/image.jpg" width="150" alt="JSDoc Logo">

---

## Introduction

### What is JSDoc?

**JSDoc** is a documentation generation tool for JavaScript code. It allows developers to add comments in a specific format, enabling **automatic documentation generation**.

This helps teams understand:
- Code functionality  
- Function parameters  
- Return values  
- Data types  
- and more!

---

## Basic Syntax

JSDoc uses a syntax similar to JavaDoc and other documentation tools. It involves adding **special comments** to your code using a specific format.

```js
/**
 * Adds two numbers together.
 * @param {number} a - The first number.
 * @param {number} b - The second number.
 * @returns {number} The sum of a and b.
 */
function add(a, b) {
  return a + b;
}

/**
 * Subtracts one number from another.
 * @param {number} a - The number to subtract from.
 * @param {number} b - The number to subtract.
 * @returns {number} The result of a minus b.
 * @example
 * // returns 2
 * subtract(5, 3);
 */
function subtract(a, b) {
  return a - b;
}

/**
 * Multiplies two numbers together.
 * @param {number} a - The first number.
 * @param {number} b - The second number.
 * @returns {number} The product of a and b.
 * @example
 * // returns 15
 * multiply(5, 3);
 */
function multiply(a, b) {
  return a * b;
}

/**
 * Divides one number by another.
 * @param {number} a - The dividend (number to be divided).
 * @param {number} b - The divisor (number to divide by).
 * @returns {number} The result of a divided by b.
 * @throws {Error} If the divisor is 0.
 * @example
 * // returns 2
 * divide(6, 3);
 */
function divide(a, b) {
  if (b === 0) throw new Error("Division by zero is not allowed.");
  return a / b;
}

// Example outputs
console.log("Add:", add(5, 3));          // 8
console.log("Subtract:", subtract(5, 3)); // 2
console.log("Multiply:", multiply(5, 3)); // 15
console.log("Divide:", divide(6, 3));     // 2

---

```


## 🏷️ Common Tags and Types

| Tag | Description |
|------|-------------|
| `@param` | Describes a function parameter. |
| `@returns` | Describes the return value. |
| `@type` | Specifies the data type of a variable. |
| `@description` | Adds a detailed explanation of the code. |
| `@example` | Provides an example usage of the function. |
| `@see` | Adds references to other related documentation or resources. |

Example with multiple tags:

```js
/**
 * Calculates the area of a rectangle.
 * @param {number} width - Width of the rectangle.
 * @param {number} height - Height of the rectangle.
 * @returns {number} The area of the rectangle.
 * @example
 * // returns 20
 * area(4, 5);
 */
function area(width, height) {
  return width * height;
}
```

---

## Installation

### How to Install JSDoc

Install **globally**:

```bash
npm install -g jsdoc
```

Or install **for a single project**:

```bash
npm install --save-dev jsdoc
```

---

## Usage

### Adding Documentation Comments

To start documenting code, add comments starting with `/**` above the code block you want to document — whether it's a **module, class, method, or function**.

**Simple Example:**

```js
/** Greets the user with a message. */
function greet() {
  console.log("Hello, World!");
}
```

**Detailed Example with Tags:**

```js
/**
 * Greets a user by name.
 * @param {string} name - The name of the user.
 * @returns {string} Greeting message.
 */
function greetUser(name) {
  return `Hello, ${name}!`;
}
```

**Tip:**  
The more descriptive your JSDoc comments, the more helpful your generated API documentation will be!

---

## Exporting Documentation

After adding comments, generate your documentation website using the command:

```bash
jsdoc path/to/your/file.js
```

Or to generate documentation for an entire project folder:

```bash
jsdoc ./src
```

This will create a **documentation website** (by default, inside a folder named `/out`) that you can open in your browser.

---

## Example Tutorial

**Click to Watch:** [JSDoc Documentation Tutorial (YouTube)](https://www.youtube.com/watch?v=Nqv6UkTROak&t=1s)

---

## Advantages and Disadvantages

### Advantages

#### 1. Self-Documentation
- **Advantage:** JSDoc embeds documentation directly within code.
- **Why it matters:** Improves readability and helps developers understand function usage without external references.

#### 2. Automated Documentation Generation
- **Advantage:** Automatically generate up-to-date docs using JSDoc CLI.
- **Why it matters:** Saves time and prevents inconsistencies.

#### 3. IDE Integration
- **Advantage:** Supported by editors like VS Code for autocompletion and tooltips.
- **Why it matters:** Enhances the developer experience.

#### 4. Type Checking and IntelliSense
- **Advantage:** Supports `@type` tags for data type specification.
- **Why it matters:** Helps catch type errors early and improves IntelliSense accuracy.

---

### Disadvantages

#### 1. Overhead in Code Maintenance
- **Disadvantage:** Requires additional effort to maintain documentation.
- **Consideration:** Weigh the time spent vs. benefits gained.

#### 2. Potential for Outdated Documentation
- **Disadvantage:** Comments may become outdated if not updated with code changes.
- **Consideration:** Update JSDoc during code reviews.

#### 3. Learning Curve for New Developers
- **Disadvantage:** JSDoc syntax may be unfamiliar to beginners.
- **Consideration:** Provide internal guides or training.

#### 4. Potential for Redundancy
- **Disadvantage:** May duplicate information already clear from code.
- **Consideration:** Keep comments concise and meaningful.

---

## Summary

| Aspect | Benefit |
|---------|----------|
| **Documentation Style** | Embedded directly in code |
| **Tool** | Generates static HTML docs |
| **Integration** | Supported in modern IDEs |
| **Best Use Case** | Large or collaborative JavaScript projects |

In conclusion, **JSDoc** is a powerful tool that enhances code clarity, maintains consistency, and integrates well into development workflows. However, its benefits come with a need for consistent upkeep and balanced usage.

---

## References

- [Official JSDoc Website](https://jsdoc.app/)
- [GitHub JSDoc Repository](https://github.com/jsdoc/jsdoc)
- [JSDoc Tags Reference](https://jsdoc.app/tags.html)

---


