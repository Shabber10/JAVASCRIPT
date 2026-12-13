# ✅ Mini-Project 4: Interactive To-Do App (DOM & localStorage)

> **When to build this:** Right after **Phase 5 (Day 27)**  
> **Time estimate:** 60–90 minutes  
> **Runtime:** Browser (`index.html` + `style.css` + `app.js`)

---

## 🎯 What You Will Build
A clean, responsive **To-Do List Web App** in pure HTML, CSS, and Vanilla JavaScript. Users can add tasks, toggle completion, delete tasks, filter by status (`All`, `Active`, `Completed`), and keep all tasks saved across page refreshes using `localStorage`.

### Prerequisites (Phase 5 Concepts)
- DOM selectors & creating elements safely (`textContent`, `DocumentFragment`) (Day 23)
- Event listeners & **Event Delegation** (Day 24)
- `localStorage` with `JSON.stringify()` / `JSON.parse()` (Day 25)
- `try / catch` error handling for corrupted storage data (Day 27)

---

## 🪜 Step-by-Step Milestones

### Milestone 1: HTML Structure & Clean Light-Mode Styling
Create `index.html` and `style.css` with:
- A `<form>` containing an `<input>` and an **Add** button
- Filter buttons (`All`, `Active`, `Completed`)
- A `<ul id="todo-list">` container and a task counter

### Milestone 2: State + `localStorage` Persistence
Create `loadTodos()` and `saveTodos(todos)` in `app.js`:
- Store todos as `[{ id, text, completed }]` under key `"js_masterclass_todos"`.
- Wrap `JSON.parse()` in `try / catch` so corrupted storage never crashes the app.

### Milestone 3: Safe DOM Rendering
Write `render()` that:
- Filters `todos` based on `currentFilter` (`"all"`, `"active"`, `"completed"`).
- Builds `<li>` elements using `document.createElement()` and `textContent` (preventing XSS!).
- Uses `DocumentFragment` for a single DOM update.

### Milestone 4: Event Delegation
Attach **one** `click` listener to `#todo-list` instead of separate listeners on every button. Use `event.target.closest("[data-action]")` to handle `toggle` and `delete`.

---

## 🖥️ Expected Behavior
1. Typing a task and pressing **Enter** or clicking **Add** appends it to the list and saves to `localStorage`.
2. Clicking a task checkbox toggles its completed state (with strikethrough styling).
3. Clicking **Delete** removes the task.
4. Clicking **All / Active / Completed** filters the visible list.
5. Refreshing the browser preserves all tasks!

---

## 🚀 Starter Code

Create a folder `todo-app/` with `index.html`, `style.css`, and `app.js`.

**`index.html`**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Phase 4: Interactive To-Do App</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <main class="app">
    <h1>To-Do List</h1>

    <form id="todo-form" class="todo-form">
      <input
        id="todo-input"
        type="text"
        placeholder="Add a new task..."
        autocomplete="off"
        required
      />
      <button type="submit">Add</button>
    </form>

    <div class="controls">
      <div class="filters" id="filters">
        <button type="button" data-filter="all" class="active">All</button>
        <button type="button" data-filter="active">Active</button>
        <button type="button" data-filter="completed">Completed</button>
      </div>
      <span id="task-count">0 items left</span>
    </div>

    <ul id="todo-list" class="todo-list"></ul>
  </main>

  <script src="app.js"></script>
</body>
</html>
```

**`app.js` (Starter)**
```javascript
// app.js — Phase 4 Mini-Project

const STORAGE_KEY = "js_masterclass_todos";

let todos = loadTodos();
let currentFilter = "all";

const form = document.querySelector("#todo-form");
const input = document.querySelector("#todo-input");
const list = document.querySelector("#todo-list");
const filters = document.querySelector("#filters");
const taskCount = document.querySelector("#task-count");

function loadTodos() {
  // TODO Milestone 2: Read from localStorage with try/catch
  return [];
}

function saveTodos() {
  // TODO Milestone 2: Save todos array as JSON to localStorage
}

function render() {
  // TODO Milestone 3: Filter todos, build DOM with DocumentFragment & textContent
}

// TODO Milestone 4: Handle form submit, #todo-list click delegation, and #filters click
render();
```

---

## ✅ Complete Solution

<details>
<summary>Click to reveal the complete CSS & JS solution (try building it yourself first!)</summary>

**`style.css`**
```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, sans-serif;
  background: #f8fafc;
  color: #0f172a;
  display: grid;
  place-items: center;
  min-height: 100vh;
  padding: 1rem;
}

.app {
  width: 100%;
  max-width: 480px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 1.5rem;
  box-shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
}

h1 {
  margin: 0 0 1rem;
  font-size: 1.5rem;
}

.todo-form {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.todo-form input {
  flex: 1;
  padding: 0.6rem 0.75rem;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 1rem;
}

.todo-form button {
  padding: 0.6rem 1rem;
  border: none;
  border-radius: 8px;
  background: #2563eb;
  color: #ffffff;
  font-weight: 600;
  cursor: pointer;
}

.controls {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  font-size: 0.875rem;
  color: #475569;
}

.filters {
  display: flex;
  gap: 0.35rem;
}

.filters button {
  padding: 0.3rem 0.65rem;
  border: 1px solid #e2e8f0;
  background: #f8fafc;
  border-radius: 6px;
  cursor: pointer;
}

.filters button.active {
  background: #2563eb;
  color: #ffffff;
  border-color: #2563eb;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.todo-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.65rem 0.75rem;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
}

.todo-item label {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  cursor: pointer;
  flex: 1;
}

.todo-item.completed span {
  text-decoration: line-through;
  color: #94a3b8;
}

.delete-btn {
  border: none;
  background: transparent;
  color: #dc2626;
  font-weight: 600;
  cursor: pointer;
}
```

**`app.js`**
```javascript
// app.js — Phase 4 Mini-Project (Complete Solution)

const STORAGE_KEY = "js_masterclass_todos";

let todos = loadTodos();
let currentFilter = "all";

const form = document.querySelector("#todo-form");
const input = document.querySelector("#todo-input");
const list = document.querySelector("#todo-list");
const filters = document.querySelector("#filters");
const taskCount = document.querySelector("#task-count");

function loadTodos() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return [];
    const parsed = JSON.parse(raw);
    return Array.isArray(parsed) ? parsed : [];
  } catch {
    return [];
  }
}

function saveTodos() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(todos));
}

function getFilteredTodos() {
  if (currentFilter === "active") return todos.filter((t) => !t.completed);
  if (currentFilter === "completed") return todos.filter((t) => t.completed);
  return todos;
}

function render() {
  list.innerHTML = "";
  const fragment = document.createDocumentFragment();
  const visibleTodos = getFilteredTodos();

  for (const todo of visibleTodos) {
    const li = document.createElement("li");
    li.className = `todo-item${todo.completed ? " completed" : ""}`;
    li.dataset.id = todo.id;

    const label = document.createElement("label");

    const checkbox = document.createElement("input");
    checkbox.type = "checkbox";
    checkbox.checked = todo.completed;
    checkbox.dataset.action = "toggle";

    const span = document.createElement("span");
    span.textContent = todo.text;

    const deleteBtn = document.createElement("button");
    deleteBtn.type = "button";
    deleteBtn.className = "delete-btn";
    deleteBtn.textContent = "Delete";
    deleteBtn.dataset.action = "delete";

    label.append(checkbox, span);
    li.append(label, deleteBtn);
    fragment.appendChild(li);
  }

  list.appendChild(fragment);

  const remaining = todos.filter((t) => !t.completed).length;
  taskCount.textContent = `${remaining} ${remaining === 1 ? "item" : "items"} left`;
}

form.addEventListener("submit", (event) => {
  event.preventDefault();
  const text = input.value.trim();
  if (!text) return;

  todos.push({
    id: String(Date.now()),
    text,
    completed: false,
  });

  saveTodos();
  render();
  input.value = "";
  input.focus();
});

list.addEventListener("click", (event) => {
  const actionEl = event.target.closest("[data-action]");
  if (!actionEl) return;

  const itemEl = actionEl.closest(".todo-item");
  const id = itemEl?.dataset.id;
  if (!id) return;

  if (actionEl.dataset.action === "toggle") {
    todos = todos.map((t) =>
      t.id === id ? { ...t, completed: !t.completed } : t
    );
  } else if (actionEl.dataset.action === "delete") {
    todos = todos.filter((t) => t.id !== id);
  }

  saveTodos();
  render();
});

filters.addEventListener("click", (event) => {
  const btn = event.target.closest("[data-filter]");
  if (!btn) return;

  currentFilter = btn.dataset.filter;
  for (const el of filters.querySelectorAll("button")) {
    el.classList.toggle("active", el === btn);
  }
  render();
});

render();
```

</details>

---

[⬅️ Previous Project: Weather App](phase-3-weather-app.md) | [Next: Day 31 TaskMaster Pro Capstone ➡️](../DAY-31%20Complete%20Real-World%20Project/1.%20Project%20Architecture%2C%20State%20Store%2C%20and%20ES%20Modules%20Design.md)
