# 📚 Phase 3 Mini-Project: Library & Member Manager (Functions, Closures & OOP)

> **Recommended After:** Phase 3 (Day 17) | **Runtime:** Node.js (`node library.js`) | **Difficulty:** Intermediate-Beginner

## 🎯 What You Will Build
A command-line **Library & Member Manager** that tracks books, borrowing/returning, and late-fee calculations using **functions, closures, ES6 classes, private fields (`#`), and iterators**—bridging Phase 3 theory into a real program before you start Asynchronous JavaScript in Phase 4.

---

## 🧠 Concepts Practiced
- **Functions & Arrow Functions (Days 11–12):** Reusable methods and clean callbacks
- **Closures (Day 13):** A private `createIdGenerator()` counter closure that remembers the next ID
- **Prototypes & ES6 Classes (Days 14–15):** `Book` and `Library` classes with `constructor()`
- **Private Class Fields (Day 16):** `#books` and `#borrowedCount` encapsulated inside `Library`
- **Iterators (Day 17):** `[Symbol.iterator]()` so you can loop over a `Library` directly with `for...of`

---

## 🛠️ Step-by-Step Milestones

### Milestone 1 — Closure-Based ID Generator
Write a function `createIdGenerator(prefix = "BK")` that returns a function. Each call returns `"BK-1"`, `"BK-2"`, `"BK-3"`, etc., without using any global counter variable.

### Milestone 2 — `Book` Class
Create a `Book` class with `id`, `title`, `author`, and `isBorrowed` (default `false`). Add `borrow()` and `returnBook()` methods that return a status message.

### Milestone 3 — `Library` Class with Private Fields (`#`)
Create a `Library` class with `#books = []`. Add:
- `addBook(title, author)` (uses your closure ID generator)
- `borrowBook(id)` and `returnBook(id)`
- `get availableBooks()` getter returning only unborrowed books

### Milestone 4 — Make `Library` Iterable (`[Symbol.iterator]`)
Add `[Symbol.iterator]()` to `Library` so `for (const book of myLibrary)` works directly!

---

## 🚀 Starter Code (Try Building Each Milestone Yourself First!)

```javascript
// library.js
// 1. Implement createIdGenerator(prefix) using a closure

// 2. Implement class Book

// 3. Implement class Library with #books and [Symbol.iterator]()

// 4. Test your library:
// const lib = new Library("City Central");
// lib.addBook("Clean Code", "Robert C. Martin");
// lib.addBook("Eloquent JavaScript", "Marijn Haverbeke");
// console.log(lib.borrowBook("BK-1"));
// for (const book of lib) {
//   console.log(book.id, book.title, book.isBorrowed);
// }
```

---

## ✅ Expected Output (When Complete)

```text
Borrowed "Clean Code" (BK-1)
BK-1 Clean Code true
BK-2 Eloquent JavaScript false
Available count: 1
```

---

<details>
<summary>💡 Full Reference Solution (Try the milestones above first!)</summary>

```javascript
// library.js
function createIdGenerator(prefix = "BK") {
  let nextId = 1;
  return () => `${prefix}-${nextId++}`;
}

class Book {
  constructor(id, title, author) {
    this.id = id;
    this.title = title;
    this.author = author;
    this.isBorrowed = false;
  }

  borrow() {
    if (this.isBorrowed) return `"${this.title}" is already borrowed.`;
    this.isBorrowed = true;
    return `Borrowed "${this.title}" (${this.id})`;
  }

  returnBook() {
    if (!this.isBorrowed) return `"${this.title}" was not borrowed.`;
    this.isBorrowed = false;
    return `Returned "${this.title}" (${this.id})`;
  }
}

class Library {
  #books = [];
  #nextId = createIdGenerator("BK");

  constructor(name) {
    this.name = name;
  }

  addBook(title, author) {
    const book = new Book(this.#nextId(), title, author);
    this.#books.push(book);
    return book;
  }

  borrowBook(id) {
    const book = this.#books.find((b) => b.id === id);
    return book ? book.borrow() : `Book ${id} not found.`;
  }

  returnBook(id) {
    const book = this.#books.find((b) => b.id === id);
    return book ? book.returnBook() : `Book ${id} not found.`;
  }

  get availableBooks() {
    return this.#books.filter((b) => !b.isBorrowed);
  }

  [Symbol.iterator]() {
    let index = 0;
    const books = this.#books;
    return {
      next() {
        return index < books.length
          ? { value: books[index++], done: false }
          : { value: undefined, done: true };
      },
    };
  }
}

const lib = new Library("City Central");
lib.addBook("Clean Code", "Robert C. Martin");
lib.addBook("Eloquent JavaScript", "Marijn Haverbeke");

console.log(lib.borrowBook("BK-1"));
for (const book of lib) {
  console.log(book.id, book.title, book.isBorrowed);
}
console.log("Available count:", lib.availableBooks.length);
```

</details>

---

[⬅️ Back to Mini-Project Gallery](README.md) | [🏠 Back to Course Home](../README.md)
