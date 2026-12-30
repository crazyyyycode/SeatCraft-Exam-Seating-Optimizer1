# SeatCraft – Exam Seating Optimizer

## About the Project

SeatCraft is a web-based application designed to automate examination seating arrangements. It helps manage student records, classroom layouts, accessible seating and seating conflicts.

## Features

- Student CSV upload
- Student record management
- Multiple classroom layouts
- Custom classroom dimensions
- Available, broken and accessible seat management
- Automatic seating allocation
- Penalty-based seating optimization
- Manual seat swapping
- Student roll number search
- Seating plan CSV export
- Print seating arrangement

## Technologies Used

- HTML
- CSS
- JavaScript
- CSV
- GitHub
- GitHub Pages

## Project Structure

```text
SeatCraft/
├── index.html
├── style.css
├── script.js
├── data/
│   └── students.csv
├── documentation/
├── screenshots/
└── README.md
```

## How to Run the Project

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` using Live Server.
4. Load sample students or upload a CSV file.
5. Select a classroom.
6. Generate the seating arrangement.
7. Search, swap, export or print the seating plan.

## CSV Format

The student CSV file must contain:

- roll_no
- name
- subject
- accessibility

Accessibility values must be Yes or No.

## Optimization Method

The application uses a penalty-based heuristic approach.

- Same-subject adjacent students: 10 penalty points.
- Consecutive roll-number adjacent students: 5 penalty points.

The system tests multiple arrangements and selects the one with the lowest calculated penalty.

## Limitations

The current application does not include a database or authentication system. The seating optimization method does not guarantee a globally optimal solution.

## Project Links

**Live Website:** Add your deployed website URL here.

**GitHub Repository:** Add your GitHub repository URL here.

## Developer

SeatCraft – Exam Seating Optimizer  
Academic Project – Stage 5 Final Submission