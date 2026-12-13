# 🛠️ JavaScript Masterclass Environment Setup Guide

Welcome to the **Comprehensive JavaScript Masterclass (ES5 to ES2024+)**! This guide walks you through setting up a professional, modern JavaScript development environment on **Windows**, **macOS**, and **Linux**.

---

## 📌 Table of Contents
1. [Prerequisites & System Requirements](#1-prerequisites--system-requirements)
2. [Installing Node.js & npm (Using NVM)](#2-installing-nodejs--npm-using-nvm)
3. [Configuring Visual Studio Code](#3-configuring-visual-studio-code)
4. [Essential VS Code Extensions](#4-essential-vs-code-extensions)
5. [Browser Developer Tools Setup](#5-browser-developer-tools-setup)
6. [Creating Your First Modern ES Module Project](#6-creating-your-first-modern-es-module-project)
7. [Configuring Code Quality Tools (ESLint & Prettier)](#7-configuring-code-quality-tools-eslint--prettier)
8. [Troubleshooting Common Setup Errors](#8-troubleshooting-common-setup-errors)
9. [ECMAScript Version Reference Guide](#9-ecmascript-version-reference-guide)

---

## 1. Prerequisites & System Requirements

To follow this course, you need:
- An operating system: Windows 10/11, macOS 12+, or Ubuntu 20.04+ (or any modern Linux distribution).
- Administrator privileges to install system software.
- A modern web browser: **Google Chrome**, **Firefox Developer Edition**, or **Brave**.
- A text editor or IDE: **Visual Studio Code (VS Code)** is strongly recommended.

---

## 2. Installing Node.js & npm (Using NVM)

> **New to the Terminal? Read This First!**
> A **terminal** (also called a command line or shell) is just a text window where you type short commands instead of clicking buttons.
> - **On Windows:** Press the `Windows` key, type **`PowerShell`**, and click **Windows PowerShell**.
> - **On macOS:** Press `Cmd + Space`, type **`Terminal`**, and press `Enter`.
> - **Inside VS Code:** Press `` Ctrl + ` `` (backtick) to open a terminal right inside your editor.
>
> *Tip: When you see a command like `node -v`, copy and paste it into the terminal and press `Enter` to run it.*

While JavaScript was born in the browser, modern JavaScript development (transpilation, testing, bundling, runtime execution) relies heavily on **Node.js** and its package manager **npm**.

We strongly recommend installing Node.js via a **Node Version Manager (nvm)** rather than direct system installers. This allows you to switch between Node versions effortlessly and avoids permission issues (`EACCES`) when installing global packages.

### Recommended Version
- **Node.js:** v20.x LTS or v22.x LTS (Supports all modern ECMAScript features up to ES2024).
- **npm:** v10.x+

---

### A. Windows Installation (nvm-windows)

1. Download the latest installer from the official repository:
   👉 [Download nvm-setup.exe from nvm-windows releases](https://github.com/coreybutler/nvm-windows/releases)
2. Run `nvm-setup.exe` and follow the on-screen instructions.
3. Open a **new** PowerShell or Command Prompt terminal and verify:
   ```powershell
   nvm version
   ```
4. Install the latest Long-Term Support (LTS) release of Node.js:
   ```powershell
   nvm install lts
   nvm use lts
   ```
5. Verify Node.js and npm installations:
   ```powershell
   node -v
   npm -v
   ```
   *Expected Output:*
   ```text
   v20.18.0 (or v22.x.x)
   10.8.2 (or newer)
   ```

---

### B. macOS & Linux Installation (nvm)

1. Open your terminal and install `nvm` using curl:
   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
   ```
2. Reload your shell profile:
   ```bash
   export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
   [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
   source ~/.bashrc   # Or ~/.zshrc on macOS
   ```
3. Install and activate Node.js LTS:
   ```bash
   nvm install --lts
   nvm use --lts
   ```
4. Confirm installation:
   ```bash
   node -v
   npm -v
   ```

---

## 3. Configuring Visual Studio Code

Visual Studio Code is the industry standard for modern JavaScript development.

1. Download and install VS Code: 👉 [https://code.visualstudio.com/](https://code.visualstudio.com/)
2. Open VS Code settings (`Ctrl + ,` on Windows/Linux or `Cmd + ,` on macOS).
3. Search for **Format On Save** and enable it:
   ```json
   "editor.formatOnSave": true
   ```
4. Configure default formatter as Prettier:
   ```json
   "editor.defaultFormatter": "esbenp.prettier-vscode"
   ```

---

## 4. Essential VS Code Extensions

Open the Extensions view (`Ctrl + Shift + X` or `Cmd + Shift + X`) and install:

| Extension Name | Publisher | Purpose |
|---|---|---|
| **ESLint** | Microsoft | Real-time static analysis and bug prevention. |
| **Prettier - Code formatter** | Prettier | Automated, opinionated code formatting on save. |
| **Live Server** | Ritwick Dey | Spawns a local development server with live reload for HTML/JS. |
| **Quokka.js** | Wallaby.js | Instant scratchpad running JavaScript inline as you type. |
| **Code Runner** | Jun Han | Run individual `.js` files with a single click (`Ctrl + Alt + N`). |
| **JavaScript (ES6) code snippets** | charalampos karypidis | Fast boilerplate snippets for modern ES6+ syntax. |

---

## 5. Browser Developer Tools Setup

Every modern browser includes an advanced JavaScript debugging suite:

### Accessing Developer Tools
- **Shortcut:** Press `F12` or `Ctrl + Shift + I` (`Cmd + Option + I` on macOS).
- **Core Panels to Master:**
  1. **Console:** Interactive REPL to execute JavaScript, inspect errors, and view `console.log()` statements.
  2. **Sources / Debugger:** Set breakpoints, step through functions (`Step Over`, `Step Into`), and inspect variables on the call stack.
  3. **Network:** Monitor HTTP fetch requests, inspect headers, status codes, and JSON response bodies.
  4. **Application / Storage:** Inspect `localStorage`, `sessionStorage`, `IndexedDB`, and browser Cookies.

---

## 6. Creating Your First Modern ES Module Project

Modern JavaScript projects use **ECMAScript Modules (ESM)** natively.

1. Open your terminal and create a new project directory:
   ```bash
   mkdir modern-js-starter
   cd modern-js-starter
   ```
2. Initialize a standard `package.json`:
   ```bash
   npm init -y
   ```
3. Enable native ES Modules by adding `"type": "module"` to `package.json`:
   ```json
   {
     "name": "modern-js-starter",
     "version": "1.0.0",
     "type": "module",
     "scripts": {
       "start": "node index.js"
     }
   }
   ```
4. Create an entry file `index.js`:
   ```javascript
   // File: index.js
   const greet = (name) => `Hello, ${name}! Welcome to Modern ECMAScript.`;
   console.log(greet("Developer"));

   // Test modern ES2020 Nullish Coalescing & Optional Chaining:
   const user = { profile: { theme: null } };
   const currentTheme = user.profile?.theme ?? "dark-mode";
   console.log(`Active Theme: ${currentTheme}`);
   ```
5. Run the file using Node.js:
   ```bash
   node index.js
   ```
   *Expected Output:*
   ```text
   Hello, Developer! Welcome to Modern ECMAScript.
   Active Theme: dark-mode
   ```

---

## 7. Configuring Code Quality Tools (ESLint & Prettier)

Automated linting catches bugs (like undeclared variables or syntax errors) before execution.

1. Install ESLint and Prettier locally in your project:
   ```bash
   npm install --save-dev eslint prettier eslint-config-prettier
   ```
2. Initialize ESLint configuration:
   ```bash
   npm init @eslint/config
   ```
3. Create a `.prettierrc` configuration file in the project root:
   ```json
   {
     "semi": true,
     "singleQuote": true,
     "trailingComma": "es5",
     "tabWidth": 2,
     "printWidth": 100
   }
   ```

---

## 8. Troubleshooting Common Setup Errors

### Error 1: `SyntaxError: Cannot use import statement outside a module`
- **Cause:** You attempted to use modern `import / export` syntax in a Node.js project without configuring module mode.
- **Fix:** Add `"type": "module"` to your `package.json`, or rename the file extension from `.js` to `.mjs`. In browser HTML, add `type="module"` to the script tag:
  ```html
  <script type="module" src="app.js"></script>
  ```

### Error 2: `CORS policy: Cross origin requests are only supported for protocol schemes: http, https...`
- **Cause:** Opening an HTML file directly via `file:///C:/Users/.../index.html` restricts ES Module imports for security reasons.
- **Fix:** Serve the file through a local web server:
  - In VS Code: Right-click `index.html` and click **"Open with Live Server"**.
  - Or run: `npx serve .`

### Error 3: `'node' is not recognized as an internal or external command` (Windows)
- **Cause:** The Node.js installation directory is missing from your system `PATH` environment variable.
- **Fix:** Restart your terminal or computer after installing `nvm`. In PowerShell, run `nvm use lts` as Administrator.

---

## 9. ECMAScript Version Reference Guide

Throughout this course, every feature explicitly references its official ECMAScript (ES) specification milestone:

| Edition | Year | Notable Hallmark Features |
|---|---|---|
| **ES5** | 2009 | `'use strict'`, `Array` methods (`map`, `filter`, `reduce`), `JSON`, Object descriptors (`freeze`, `seal`, `defineProperty`). |
| **ES6 / ES2015** | 2015 | `let`, `const`, Arrow functions, Classes, Modules (`import`/`export`), Promises, Destructuring, Template literals, `Map`/`Set`, Symbols, Rest/Spread. |
| **ES2016 (ES7)** | 2016 | Exponentiation operator (`**`), `Array.prototype.includes()`. |
| **ES2017 (ES8)** | 2017 | `async` / `await`, `Object.values()`, `Object.entries()`, `String.prototype.padStart()` / `padEnd()`. |
| **ES2018 (ES9)** | 2018 | Object Rest/Spread (`{ ...obj }`), `Promise.prototype.finally()`, Async iteration (`for-await-of`). |
| **ES2019 (ES10)**| 2019 | `Array.prototype.flat()` & `flatMap()`, `Object.fromEntries()`, `String.prototype.trimStart()` / `trimEnd()`, Optional catch binding. |
| **ES2020 (ES11)**| 2020 | Optional Chaining (`?.`), Nullish Coalescing (`??`), `BigInt`, `Promise.allSettled()`, Dynamic `import()`, `globalThis`. |
| **ES2021 (ES12)**| 2021 | Logical Assignment (`&&=`, `\|\|=`, `??=`), Numeric separators (`1_000_000`), `Promise.any()`, `String.prototype.replaceAll()`. |
| **ES2022 (ES13)**| 2022 | Class private fields (`#private`), Static initialization blocks, Top-level `await`, `Array.prototype.at()`, `Object.hasOwn()`, Error cause chaining. |
| **ES2023 (ES14)**| 2023 | Change array by copy (`toSorted()`, `toReversed()`, `toSpliced()`, `with()`), `Array.prototype.findLast()` & `findLastIndex()`. |
| **ES2024 (ES15)**| 2024 | `Promise.withResolvers()`, `Object.groupBy()`, `Map.groupBy()`, Well-formed Unicode strings, RegExp `v` flag. |

---

You are now fully configured and ready to master JavaScript from fundamentals to advanced enterprise architectures!
