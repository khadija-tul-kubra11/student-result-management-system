# Student Result Management System

A complete student management system implemented in **two versions**:
- **Assembly (EMU8086)** – DOS console application
- **C++ GUI (Win32 API)** – Windows desktop application

## Features (Both Versions)

- ✅ Add, Display, Search, Update, Delete students
- ✅ Input validation (names, marks, date, semester)
- ✅ Date validation with **leap year calculation**
- ✅ Calculate GPA (Grade Point Average)
- ✅ **Top 2 Performers** – automatically identifies best students
- ✅ **Export Complete Report** – class-wide performance summary

## Project Structure

- `/Assembly` – source code for EMU8086 (`.asm`)
- `/CPP_GUI` – source code for Visual Studio (`.cpp`)
- `/docs` – project report, screenshots, diagrams

## How to Run

### Assembly Version
1. Install [EMU8086](https://emu8086.en.softonic.com/)
2. Open `Assembly/student_result.asm`
3. Click **Run** or **Compile & Emulate**
4. Use keyboard to select menu options

### C++ GUI Version
1. Open `CPP_GUI/StudentResultSystem.cpp` in **Visual Studio 2022**
2. Set project to **Windows Desktop Application** (Unicode)
3. Build and run (F5)
4. Use mouse to click buttons

## Key Innovations

### 1. Top 2 Performers
Automatically calculates averages and displays the top 2 students with rank, percentage, and letter grade (A+, A, B, etc.).

### 2. Export Complete Report
Generates a detailed report for the entire class – suitable for printing, administrative review, or parent distribution.

### 3. Robust Date Validation
Validates DD/MM/YYYY format, includes leap year logic (e.g., 29/02/2024 allowed, 29/02/2023 rejected).


## Technologies Used

| Version | Language | Platform | IDE |
|---------|----------|----------|-----|
| Assembly | x86 Assembly (16-bit) | DOS | EMU8086 |
| GUI | C++ (Win32 API) | Windows | Visual Studio 2022 |

## Author

**Khadija Tul Kubra** – BSCS Student, Fatima Jinnah Women University

## License

This project was created for academic purposes (COAL course).
