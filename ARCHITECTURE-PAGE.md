# 🏗 Architecture

The Smart Productivity Dashboard follows a **modular architecture** using JavaScript ES6 modules.

---

## 📂 Project Structure

```
smart-productivity-dashboard/
│── index.html
│
├── CSS/
│   └── Style.css
│
├── JS/
│   ├── Main.js
│   ├── UI.js
│   ├── Tasks.js
│   ├── Stats.js
│   └── Habit.js
```

---

## 🔹 Module Responsibilities

### Main.js
- Handles user interactions  
- Navigation between sections  
- Theme toggle  
- Event listeners  

---

### UI.js
- Renders tasks and habits  
- Updates UI dynamically  
- Handles filtering display  

---

### Tasks.js
- Task logic (Add / Delete / Update)  
- Toggle completion  
- Data persistence  

---

### Stats.js
- Generates charts using Chart.js  
- Handles analytics data  

---

### Habit.js
- Habit logic  
- Streak calculation  
- Daily completion tracking  

---

## 🔁 Data Flow

1. User interacts with UI  
2. Events handled in Main.js  
3. Logic processed in Tasks.js / Habit.js  
4. Data stored in localStorage  
5. UI updated via UI.js  

---

## 💾 Storage

- localStorage is used to store:
  - Tasks  
  - Habits  
  - Theme preference  

---

## 🎯 Design Approach

- Modular structure  
- Separation of concerns  
- Reusable functions  
- Clean and maintainable code  