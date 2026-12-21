<div align="center">

# 🎓 Student Management System

### Manage student records from a simple C command-line menu

![C](https://img.shields.io/badge/C-2563EB?style=for-the-badge&logo=c&logoColor=white) ![Records](https://img.shields.io/badge/Records-CRUD-14B8A6?style=for-the-badge) ![Storage](https://img.shields.io/badge/Storage-Binary-F59E0B?style=for-the-badge)

[Overview](#overview) · [Features](#features) · [Build and run](#build-and-run) · [How it works](#how-it-works)

</div>

## Overview

A terminal-based Student Management System written in C. It lets users maintain student details and stores records in a binary file so they remain available when the program is run again.

## Features

- Add a student with ID, name, age, course and marks.
- Display all saved records in a formatted table.
- Search by student ID.
- Update student information or delete a record.
- Store records persistently in student.txt.
- Use a menu-driven interface with basic input validation and error messages.

## Build and run

Compile the source with GCC:

```bash
gcc student_management.c -o student_management
```

Run **./student_management** on macOS or Linux, or **student_management.exe** on Windows. The program creates student.txt in its working directory when needed.

<details>
<summary>How the record flow works</summary>

**Menu choice** → **Add, view, search, update or delete** → **Read or write binary records** → **Show a result message**

</details>

## Technology palette

C · Structures · File handling · Binary records · Control flow · Modular programming

---

A C programming project demonstrating persistent record management.
