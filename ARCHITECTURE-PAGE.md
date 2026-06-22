# 🏗 Architecture

The Smart Productivity Dashboard follows a modular architecture using JavaScript ES6 Modules and Firebase services.

---

## 📂 Project Structure

```text
smart-productivity-dashboard/
│
├── index.html
├── Login.html
├── Signup.html
│
├── CSS/
│   └── Style.css
│
├── JS/
│   ├── Firebase.js
│   ├── Login.js
│   ├── Signup.js
│   ├── Main.js
│   ├── UI.js
│   ├── Tasks.js
│   ├── Habit.js
│   └── Stats.js
```

---

## 🔹 Module Responsibilities

### Firebase.js

* Firebase configuration
* Authentication initialization
* Firestore initialization

### Login.js

* User Login
* Authentication state management

### Signup.js

* User Registration

### Main.js

* Navigation
* Theme Management
* Event Handling

### Tasks.js

* Firestore CRUD operations for tasks

### Habit.js

* Firestore CRUD operations for habits
* Streak management

### UI.js

* Dynamic rendering
* DOM updates

### Stats.js

* Analytics generation
* Chart.js integration

---

## 🔁 Data Flow

User Action

⬇

UI Events

⬇

Main.js

⬇

Tasks.js / Habit.js

⬇

Firebase Firestore

⬇

UI Update

---

## ☁️ Database

### Firestore Collections

#### tasks

* title
* priority
* dueDate
* completed
* userId

#### habits

* name
* streak
* lastCompleted
* userId
