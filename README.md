# Basic Student Record Management System

A beginner-friendly C++ project implementing core Object-Oriented Programming (OOP) concepts to manage student records efficiently. The system provides a simple Command-Line Interface (CLI) to add, view, search, update, and delete student data, complete with persistent file storage.

## Features

- **Add New Student**: Register students with an alphanumeric ID, Name, Age, Course, and GPA. Validates that the ID contains both letters and digits.
- **Display All Students**: View a neatly formatted tabular list of all saved students.
- **Search Student**: Look up a student instantly using their unique ID.
- **Update Student**: Modify an existing student's details (Name, Age, Course, or GPA).
- **Delete Student**: Remove a student record from the system using their ID.
- **Persistent Storage**: Automatically saves all student details to a local file, ensuring no data is lost between sessions. Data is loaded seamlessly back into memory when the program restarts.

## Prerequisites

- A C++ Compiler (e.g., GCC, Clang, or MSVC)
- Basic terminal or command-prompt knowledge

## Getting Started

### Compilation

You can compile the game using your preferred C++ compiler. Open your terminal in the project directory and run the following command (for GCC):

```bash
g++ main.cpp Student.cpp StudentManagementSystem.cpp -o sms
```

### Execution

Once compiled, run the executable.

On **Windows**:
```bash
./sms.exe
```

On **macOS/Linux**:
```bash
./sms
```

## Project Structure

- `main.cpp`: Entry point of the program containing the main CLI menu loop and displaying choices.
- `Student.h` & `Student.cpp`: Declares and implements the `Student` class containing attributes like ID, Name, Age, Course, and GPA.
- `StudentManagementSystem.h` & `StudentManagementSystem.cpp`: Handles the core logic, including adding, updating, searching, deleting students, and managing file storage (saving/loading).

## Concepts Implemented

- Object-Oriented Programming (Classes & Objects, Encapsulation)
- Standard Template Library (`std::vector`, `std::string`)
- File Handling (Persistent Data Storage via file streams)
- Input Validation (Validating CLI choices and string formats)
