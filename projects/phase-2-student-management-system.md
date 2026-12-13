# 🎓 Mini-Project 2: Student Management System

> **When to build this:** Right after **Phase 2 (Day 10)**  
> **Time estimate:** 45–60 minutes  
> **Runtime:** Node.js (`node student-manager.js`)

---

## 🎯 What You Will Build
A command-line **Student Management & Grade Analytics** system that stores student records, adds new students safely without mutating existing data, filters honor-roll students, computes letter grades, and generates class-wide statistics.

### Prerequisites (Phase 2 Concepts)
- Arrays and functional methods: `map()`, `filter()`, `reduce()`, `find()` (Day 06–07)
- Objects and enhanced object literals (Day 08)
- Object & array destructuring, rest/spread (`...`) (Day 09)
- `Set` for unique value extraction (Day 10)

---

## 🪜 Step-by-Step Milestones

### Milestone 1: Student Data & `addStudent()`
Start with an array of student objects (`{ id, name, scores, track }`).
Write an `addStudent(roster, newStudent)` function that returns a **new** array using the spread operator (`[...roster, newStudent]`) without mutating the original array, and prevents duplicate `id`s.

### Milestone 2: Average Score & Letter Grade with `map()`
Write `getStudentSummaries(roster)` using `.map()` and destructuring to return each student with:
- `average`: average of their `scores` array (rounded to 1 decimal place)
- `grade`: `"A"` (90+), `"B"` (80–89), `"C"` (70–79), `"D"` (60–69), or `"F"` (< 60)

### Milestone 3: Filtering & Searching
1. `getHonorRoll(roster, minAverage = 85)` — uses `.filter()` to return students meeting the threshold.
2. `findStudentById(roster, id)` — uses `.find()` to return a single student or `null`.
3. `getUniqueTracks(roster)` — uses `new Set(...)` to list all unique study tracks.

### Milestone 4: Class Analytics with `reduce()`
Write `getClassStats(roster)` using `.reduce()` to calculate:
- Total number of students
- Overall class average
- Highest-scoring student

---

## 🖥️ Expected Output

```text
=== Student Management System ===
Total Students: 5
Unique Tracks: Frontend, Backend, Fullstack

--- Student Summaries ---
Alice (Frontend) -> Avg: 92.3 | Grade: A
Bob (Backend) -> Avg: 78.7 | Grade: C
Charlie (Fullstack) -> Avg: 88.3 | Grade: B
Diana (Frontend) -> Avg: 95.0 | Grade: A
Evan (Backend) -> Avg: 64.0 | Grade: D

--- Honor Roll (Avg >= 85) ---
- Diana: 95
- Alice: 92.3
- Charlie: 88.3

--- Class Statistics ---
Class Average: 83.7
Top Performer: Diana (95)
```

---

## 🚀 Starter Code

Create a file named `student-manager.js`:

```javascript
// student-manager.js — Phase 2 Mini-Project

const initialStudents = [
  { id: 1, name: "Alice", scores: [95, 90, 92], track: "Frontend" },
  { id: 2, name: "Bob", scores: [76, 82, 78], track: "Backend" },
  { id: 3, name: "Charlie", scores: [88, 85, 92], track: "Fullstack" },
  { id: 4, name: "Diana", scores: [94, 96, 95], track: "Frontend" },
];

function calculateAverage(scores) {
  // TODO: Use reduce() to compute average rounded to 1 decimal
}

function getLetterGrade(avg) {
  // TODO: Return A, B, C, D, or F
}

function addStudent(roster, newStudent) {
  // TODO Milestone 1: Check duplicate id, return new array with spread
}

function getStudentSummaries(roster) {
  // TODO Milestone 2: Use map() + destructuring
}

function getHonorRoll(roster, minAverage = 85) {
  // TODO Milestone 3: Use filter() and sort descending
}

function getUniqueTracks(roster) {
  // TODO Milestone 3: Use Set
}

function getClassStats(roster) {
  // TODO Milestone 4: Use reduce()
}

// Test your implementation:
const updatedRoster = addStudent(initialStudents, {
  id: 5,
  name: "Evan",
  scores: [60, 68, 64],
  track: "Backend",
});

console.log("=== Student Management System ===");
console.log("Total Students:", updatedRoster.length);
```

Run it with:
```bash
node student-manager.js
```

---

## ✅ Complete Solution

<details>
<summary>Click to reveal the complete solution (try building it yourself first!)</summary>

```javascript
// student-manager.js — Phase 2 Mini-Project (Complete Solution)

const initialStudents = [
  { id: 1, name: "Alice", scores: [95, 90, 92], track: "Frontend" },
  { id: 2, name: "Bob", scores: [76, 82, 78], track: "Backend" },
  { id: 3, name: "Charlie", scores: [88, 85, 92], track: "Fullstack" },
  { id: 4, name: "Diana", scores: [94, 96, 95], track: "Frontend" },
];

function calculateAverage(scores) {
  if (!scores.length) return 0;
  const total = scores.reduce((sum, score) => sum + score, 0);
  return Number((total / scores.length).toFixed(1));
}

function getLetterGrade(avg) {
  if (avg >= 90) return "A";
  if (avg >= 80) return "B";
  if (avg >= 70) return "C";
  if (avg >= 60) return "D";
  return "F";
}

function addStudent(roster, newStudent) {
  const exists = roster.some(({ id }) => id === newStudent.id);
  if (exists) {
    console.log(`Warning: Student with id ${newStudent.id} already exists.`);
    return roster;
  }
  return [...roster, newStudent];
}

function getStudentSummaries(roster) {
  return roster.map(({ id, name, scores, track }) => {
    const average = calculateAverage(scores);
    const grade = getLetterGrade(average);
    return { id, name, track, average, grade };
  });
}

function getHonorRoll(roster, minAverage = 85) {
  return getStudentSummaries(roster)
    .filter(({ average }) => average >= minAverage)
    .toSorted((a, b) => b.average - a.average);
}

function findStudentById(roster, targetId) {
  return roster.find(({ id }) => id === targetId) ?? null;
}

function getUniqueTracks(roster) {
  return [...new Set(roster.map(({ track }) => track))];
}

function getClassStats(roster) {
  const summaries = getStudentSummaries(roster);
  if (!summaries.length) {
    return { count: 0, classAverage: 0, topPerformer: null };
  }

  const { totalAvg, topPerformer } = summaries.reduce(
    (acc, student) => {
      acc.totalAvg += student.average;
      if (!acc.topPerformer || student.average > acc.topPerformer.average) {
        acc.topPerformer = student;
      }
      return acc;
    },
    { totalAvg: 0, topPerformer: null }
  );

  return {
    count: summaries.length,
    classAverage: Number((totalAvg / summaries.length).toFixed(1)),
    topPerformer,
  };
}

// --- Execution ---
const updatedRoster = addStudent(initialStudents, {
  id: 5,
  name: "Evan",
  scores: [60, 68, 64],
  track: "Backend",
});

console.log("=== Student Management System ===");
console.log(`Total Students: ${updatedRoster.length}`);
console.log(`Unique Tracks: ${getUniqueTracks(updatedRoster).join(", ")}`);

console.log("\n--- Student Summaries ---");
for (const { name, track, average, grade } of getStudentSummaries(updatedRoster)) {
  console.log(`${name} (${track}) -> Avg: ${average.toFixed(1)} | Grade: ${grade}`);
}

console.log("\n--- Honor Roll (Avg >= 85) ---");
for (const { name, average } of getHonorRoll(updatedRoster, 85)) {
  console.log(`- ${name}: ${average}`);
}

const stats = getClassStats(updatedRoster);
console.log("\n--- Class Statistics ---");
console.log(`Class Average: ${stats.classAverage}`);
console.log(
  `Top Performer: ${stats.topPerformer.name} (${stats.topPerformer.average})`
);

const found = findStudentById(updatedRoster, 3);
console.log(`\nLookup ID 3: ${found ? found.name : "Not found"}`);
```

</details>

---

[⬅️ Previous Project: Basic Calculator](phase-1-basic-calculator.md) | [Next Project: Weather App ➡️](phase-3-weather-app.md)
