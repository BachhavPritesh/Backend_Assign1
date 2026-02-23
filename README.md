# 🎓 Student CGPA API

## 📌 Project Title
Student CGPA Management REST API (In-Memory JSON Database)

---

## 🎯 Objective
The objective of this project is to build a RESTful API using Express.js that manages student academic performance records stored in an in-memory JSON array.

The API:
- Uses only GET routes
- Implements static and dynamic routes
- Follows REST principles
- Returns proper HTTP status codes
- Does not use any external database

---

## 🚀 List of Implemented Routes

| Method | Route | Description |
|--------|-------|------------|
| GET | /students | Get all students |
| GET | /students/topper | Get student with highest CGPA |
| GET | /students/average | Get average CGPA |
| GET | /students/count | Get total number of students |
| GET | /students/:id | Get student by ID |
| GET | /students/branch/:branchName | Get students by branch |

---

## 🌐 Sample API URLs

### Base URL (Deployed)
https://students-data1.onrender.com/students

### Documantation of the API
https://documenter.getpostman.com/view/50839202/2sBXcGCe9g