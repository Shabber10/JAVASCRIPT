# 🧮 Mini-Project 1: Basic Calculator

> **When to build this:** Right after **Phase 1 (Day 05)**  
> **Time estimate:** 30–45 minutes  
> **Runtime:** Node.js (`node calculator.js`) or Browser DevTools Console

---

## 🎯 What You Will Build
A clean, reusable JavaScript calculator that performs arithmetic operations (`+`, `-`, `*`, `/`, `%`, `**`), validates bad inputs (like dividing by zero or passing non-numbers), formats output with template literals, and keeps a calculation history log.

### Prerequisites (Phase 1 Concepts)
- `const` and `let` variable declarations (Day 02)
- Arithmetic, comparison, and ternary operators (Day 03)
- `if / else` and `switch` statements (Day 04)
- Template literals and string formatting (Day 05)

---

## 🪜 Step-by-Step Milestones

### Milestone 1: Core `calculate(a, operator, b)` Function
Write a function `calculate(a, operator, b)` using a `switch` statement that supports:
- `+` (addition)
- `-` (subtraction)
- `*` (multiplication)
- `/` (division)
- `%` (remainder)
- `**` (exponentiation)

Return `"Error: Unknown operator"` if an unsupported operator is passed.

### Milestone 2: Input Validation & Edge-Case Guards
Before performing any math:
1. Check that `typeof a === "number"` and `typeof b === "number"` and neither is `Number.isNaN(...)`. If invalid, return `"Error: Both inputs must be valid numbers."`.
2. Guard against division or remainder by zero (`(operator === "/" || operator === "%") && b === 0`). Return `"Error: Cannot divide by zero."`.

### Milestone 3: Calculation History Log
Create an array `const history = []` (or a formatted string log if you haven't started Phase 2 yet—we'll use a simple array here) and a wrapper function `runCalculation(a, operator, b)` that:
1. Calls `calculate(a, operator, b)`.
2. Formats the result using template literals: `` `${a} ${operator} ${b} = ${result}` ``.
3. Saves successful calculations into `history` and prints them.

### Milestone 4: Batch Test Runner
Test your calculator with valid operations, negative numbers, decimals, division by zero, and an invalid operator.

---

## 🖥️ Expected Output

```text
=== Phase 1: Basic Calculator ===
10 + 5 = 15
20 - 8 = 12
6 * 7 = 42
15 / 4 = 3.75
10 % 3 = 1
2 ** 5 = 32
Error: Cannot divide by zero.
Error: Unknown operator "^"
Error: Both inputs must be valid numbers.

--- Calculation History (6 entries) ---
1. 10 + 5 = 15
2. 20 - 8 = 12
3. 6 * 7 = 42
4. 15 / 4 = 3.75
5. 10 % 3 = 1
6. 2 ** 5 = 32
```

---

## 🚀 Starter Code

Create a file named `calculator.js` and paste this starter template:

```javascript
// calculator.js — Phase 1 Mini-Project

const history = [];

function calculate(a, operator, b) {
  // TODO Milestone 2: Validate that a and b are valid numbers

  // TODO Milestone 2: Guard against division/modulo by zero

  // TODO Milestone 1: Implement switch(operator) for +, -, *, /, %, **
}

function runCalculation(a, operator, b) {
  // TODO Milestone 3: Call calculate(), format with template literal,
  // store successful results in history, and log output.
}

console.log("=== Phase 1: Basic Calculator ===");
runCalculation(10, "+", 5);
runCalculation(20, "-", 8);
runCalculation(6, "*", 7);
runCalculation(15, "/", 4);
runCalculation(10, "%", 3);
runCalculation(2, "**", 5);
runCalculation(10, "/", 0);
runCalculation(10, "^", 2);
runCalculation("abc", "+", 5);
```

Run it with:
```bash
node calculator.js
```

---

## ✅ Complete Solution

<details>
<summary>Click to reveal the complete solution (try building it yourself first!)</summary>

```javascript
// calculator.js — Phase 1 Mini-Project (Complete Solution)

const history = [];

function calculate(a, operator, b) {
  if (
    typeof a !== "number" ||
    typeof b !== "number" ||
    Number.isNaN(a) ||
    Number.isNaN(b)
  ) {
    return "Error: Both inputs must be valid numbers.";
  }

  if ((operator === "/" || operator === "%") && b === 0) {
    return "Error: Cannot divide by zero.";
  }

  switch (operator) {
    case "+":
      return a + b;
    case "-":
      return a - b;
    case "*":
      return a * b;
    case "/":
      return a / b;
    case "%":
      return a % b;
    case "**":
      return a ** b;
    default:
      return `Error: Unknown operator "${operator}"`;
  }
}

function runCalculation(a, operator, b) {
  const result = calculate(a, operator, b);

  if (typeof result === "string" && result.startsWith("Error:")) {
    console.log(result);
    return null;
  }

  const entry = `${a} ${operator} ${b} = ${result}`;
  history.push(entry);
  console.log(entry);
  return result;
}

function printHistory() {
  console.log(`\n--- Calculation History (${history.length} entries) ---`);
  for (let i = 0; i < history.length; i++) {
    console.log(`${i + 1}. ${history[i]}`);
  }
}

console.log("=== Phase 1: Basic Calculator ===");
runCalculation(10, "+", 5);
runCalculation(20, "-", 8);
runCalculation(6, "*", 7);
runCalculation(15, "/", 4);
runCalculation(10, "%", 3);
runCalculation(2, "**", 5);
runCalculation(10, "/", 0);
runCalculation(10, "^", 2);
runCalculation("abc", "+", 5);

printHistory();
```

</details>

---

[⬅️ Back to Mini-Projects](README.md) | [Next Project: Student Management System ➡️](phase-2-student-management-system.md)
