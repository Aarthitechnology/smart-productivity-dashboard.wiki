# Challenges & Solutions

---

## 🔹 State Management

**Problem:**  
Managing data updates across multiple files.

**Solution:**  
Used modular JavaScript with centralized rendering.

---

## 🔹 Chart Rendering Issue

**Problem:**  
Charts were not displaying properly.

**Solution:**  
Rendered charts only when Stats section is active.

---

## 🔹 Dark Mode Issues

**Problem:**  
Text and chart visibility issues.

**Solution:**  
Applied dynamic colors based on theme.

---

## 🔹 Habit Streak Logic

**Problem:**  
Streak increased multiple times in a day.

**Solution:**  
Used date comparison to restrict multiple updates.

---

## 🔹 Deployment Error (404)

**Problem:**  
GitHub Pages showing 404 error.

**Solution:**  
Fixed file naming (`index.html`) and structure.

🔹 Firebase Migration

Problem:
Project initially used LocalStorage and data was not available across devices.

Solution:
Migrated tasks and habits to Firebase Firestore with user-specific storage.

🔹 Authentication Protection

Problem:
Users could directly access dashboard pages without authentication.

Solution:
Implemented Firebase Authentication state checking using onAuthStateChanged().

🔹 GitHub Pages Deployment

Problem:
Authentication and Firestore functionality behaved differently after deployment.

Solution:
Configured Firebase Authorized Domains and updated project deployment settings.