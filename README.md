# Student Record Management System (C++ Project)

This project is a **menu-driven Student Record Management System (SRMS)** built using **C++**, implementing features such as student record creation, searching, sorting, updating, deletion, undo operations, login authentication, and automatic file handling.

The system uses **vector**, **file handling**, and **stack** (for undo) to simulate real-world student database operations.

---

##  Features Implemented

###  **1. Admin Login System**
- Username & password-based authentication  
- Predefined Username: admin
- Predefined Password: 1234
- Maximum **3 attempts**  
- Prevents unauthorized access  

---

##  **2. Add Student**
- Auto-generated unique Student ID  
- Validates CGPA (0–10 only)  
- Stores: Name, Age, Department, CGPA  
- Automatically saved to `students.csv`

---

##  **3. Display All Students (Table Format)**
Shows all student records in a clean table:

- ID  
- Name  
- Age  
- Department  
- CGPA  
- **Status** (Excellent / Good / Average / Needs Improvement)  

---

## **4. Search Students**
You can search by:
- Student ID  
- Name (partial/full match, case-insensitive)  
- Department  

---

##  **5. Update Student Details**
- Update Name, Age, Department, CGPA  
- CGPA validation included  
- Automatically saved to file  

---

##  **6. Delete Student**
- Delete student by ID  
- Deleted record is stored in a **stack**  
- Allows **Undo Last Delete**  

---

## 🔹 **7. Undo Last Delete**
- Restores the most recently deleted student  
- Uses stack data structure  

---

##  **8. Sort Students**
Supports sorting by:
- **ID** (ascending)  
- **Name** (A–Z)  
- **CGPA** (highest first)  

---

##  **9. Show Topper**
Displays the student with the highest CGPA.

---

##  **10. Show Students by Department**
Filters and displays records belonging to a specific department.

---

##  **11. Automatic File Handling**
- All records are stored in `students.csv`  
- Records **load automatically** when program starts  
- Any add/update/delete operation automatically **saves to file**  
- No manual save/load required  

---

##  **Student Status Classification**
Based on CGPA:

| CGPA Range | Status              |
|------------|----------------------|
| ≥ 9.0      | Excellent            |
| ≥ 7.0      | Good                 |
| ≥ 5.0      | Average              |
| < 5.0      | Needs Improvement    |

Status is displayed for each student in the table.

---

##  **Project Structure**
- `Student` struct → Stores student attributes  
- `StudentManagementSystem` class → Handles all operations  
- Uses:
  - `vector` for dynamic storage  
  - `stack` for undo  
  - `fstream` for CSV file I/O  
  - `algorithm` for sorting and searching  

---

##  **Technologies & Concepts Used**
- C++  
- OOP (Classes, Functions)  
- Vectors  
- Stack (Undo)  
- File Handling (`ifstream`, `ofstream`)  
- Sorting & Searching  
- Login Authentication  
- Input Validation  

---

##  **How to Compile and Run**

### Compile:
```bash
g++ main.cpp -o srms

Run:
./srms


This generates and uses a file named students.csv in the same directory.