# 🎓 Student Budget and Expense Tracker

A responsive web application that helps students manage daily expenses, set monthly budgets, and understand their spending habits.

## 🌐 Live Application

**Google Cloud Run:**  
https://student-budget-tracker-794151840746.us-central1.run.app/

**GitHub Pages:**  
https://mahibur988.github.io/Student-Budget-and-Expense-Tracker/

## 📌 Project Overview

Managing money as a student can be challenging. This project provides a simple solution for recording expenses, monitoring monthly budgets, and reviewing spending patterns.

The application uses HTML, CSS, and JavaScript. Browser Local Storage keeps expense records and monthly budget information.

## ✨ Features

### 1. Expense Management
- Add new expenses.
- Edit existing expense records.
- Delete expenses.
- Organize expenses by category.
- View expense history with dates.
- Automatically calculate total expenses.

### 2. Monthly Budget Management
- Set a monthly spending budget.
- Calculate total spending.
- Display the remaining budget.
- Show budget usage with a progress bar.
- Display warnings when the budget is reached or exceeded.

### 3. Spending Reports
- View monthly spending summaries.
- See total spending, monthly budget, and remaining balance.
- Analyze spending by category.
- Display category-wise spending percentages.
- Update reports using actual expense data.

### 4. User Interface
- Navigation between Expenses, Budget, and Reports.
- Responsive desktop and mobile layouts.
- Separate background designs for different pages.
- Simple and user-friendly interface.

## 🛠️ Technologies Used

- HTML5
- CSS3
- JavaScript
- Browser Local Storage
- Git and GitHub
- Docker
- Nginx
- GitHub Pages
- Google Cloud Run
- Jira and Confluence

## 📂 Project Structure

```text
Student-Budget-and-Expense-Tracker/
│
├── index.html
├── budget.html
├── reports.html
├── Dockerfile
├── background.png
├── noon.png
├── Moonlit Campus Study Desk.png
├── screenshots/
│   ├── Screenshot 2026-12-04 142659.png
│   ├── Screenshot 2026-12-04 142707.png
│   └── Screenshot 2026-12-04 142715.png
├── README.md
└── .gitignore
```

## ⚙️ How to Run Locally

1. Clone the repository:

```bash
git clone https://github.com/Mahibur988/Student-Budget-and-Expense-Tracker.git
```

2. Open the project folder:

```bash
cd Student-Budget-and-Expense-Tracker
```

3. Open `index.html` in your web browser.

No database installation or package manager is required for the basic application.

## 🐳 Docker Setup

The project includes a Dockerfile that uses Nginx to serve the application.

### Build the Docker image

```bash
docker build -t student-budget-tracker .
```

### Run the container

```bash
docker run -d -p 8080:8080 --name student-budget-tracker student-budget-tracker
```

### Open the application

Visit:

```text
http://localhost:8080
```

### Stop the container

```bash
docker stop student-budget-tracker
```

## 💾 Data Storage

The application uses browser Local Storage to store:

- Expense records
- Monthly budget information

Data remains available in the same browser unless the stored data is cleared. Local Storage is browser-specific and is not a shared cloud database.

## 🧪 Testing

The following application features have been tested:

- Adding expenses
- Editing expenses
- Deleting expenses
- Monthly budget calculations
- Remaining budget calculations
- Category-wise spending reports
- Navigation between pages
- Background display
- Mobile responsiveness
- Budget and report updates using expense data

## 🤖 AI-Assisted Development

AI tools were used as development assistance during the project.

Examples of AI-assisted activities included:

- Understanding and improving HTML, CSS, and JavaScript code.
- Troubleshooting issues in budget calculations and report integration.
- Reviewing application logic and helping identify bugs.
- Improving documentation and explaining technical concepts.

AI-generated suggestions were reviewed, modified when necessary, and tested before being used in the application. Troubleshooting and manual testing were important parts of the development process.

## 🔀 Git Workflow

Git and GitHub were used to manage the project source code and development history.

The project development included:

- Feature branches for implementing application functionality.
- Pull requests to review and merge feature work.
- Descriptive commit messages to document code changes.
- A GitHub repository to maintain the project history.

  ### Feature Branches and Pull Requests

The project used a feature-branch workflow to organize development.

**Feature branches:**
- `feature/expense-tracking`
- `feature/budget-management`
- `feature/spending-reports`

**Merged Pull Requests:**
- PR #1: Add expense tracking feature
- PR #2: Add monthly budget management functionality
- PR #3: Add spending reports and category analytics

All three feature branches were merged into the main branch through GitHub Pull Requests.

## ☁️ Cloud Deployment

The application is deployed using Google Cloud Run.

**Live URL:**  
https://student-budget-tracker-794151840746.us-central1.run.app/

The Docker container uses Nginx to serve the static web application.

## 📋 Project Management and Documentation

Project planning and documentation were managed using:

- **Jira:** User stories, subtasks, sprint planning, and work tracking.
- **Confluence:** Project documentation, development notes, and project progress.

## 📸 Project Screenshots

### 1. Expenses Page

![Expenses Page](screenshots/Screenshot%202026-12-04%20142659.png)

### 2. Budget Management Page

![Budget Page](screenshots/Screenshot%202026-12-04%20142707.png)

### 3. Spending Reports Page

![Reports Page](screenshots/Screenshot%202026-12-04%20142715.png)

## 🔧 Troubleshooting

- If the application does not load, check that the HTML files and image assets are in the correct locations.
- If images do not appear, check their filenames and paths.
- If expense data does not appear, make sure you are using the same browser where the expenses were saved.
- If Docker does not start, check that Docker is running and port 8080 is available.
- If local data is missing, check whether browser Local Storage was cleared.

## 🎯 Project Goals

The goal of this project is to develop a practical budgeting tool for students while applying fundamental web development concepts, including HTML, CSS, JavaScript, DOM manipulation, Local Storage, Git workflows, and containerization.

## 👨‍💻 Developer

**Mahibur Rahman**  
Data Science and Business Analytics Student  
Loras College

---

*Student Budget and Expense Tracker — Manage your money wisely! 💚*
