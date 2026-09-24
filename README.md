# Daily TODO

A simple and modern daily task management application built with **PHP, MySQL, HTML, CSS, and JavaScript**. It helps you organize your daily activities, track task progress, record working time, and keep track of unfinished tasks from previous days.

## Overview

**Daily TODO** is designed to make daily task tracking simple and organized.

The application automatically creates a set of fixed daily tasks such as University Study, Web Development, AI/ML Learning, GYM, Reading Books, Research Paper, and Projects. Users can also add their own tasks, start and end tasks, track completion progress, and review completed tasks with their recorded duration.

Missed fixed tasks from previous days are also carried forward so that unfinished work does not get forgotten.

## Features

* Add custom tasks for the current day
* Automatically create predefined daily tasks
* Start and end tasks
* Track task status:

  * Pending
  * In Progress
  * Completed
* Record task start and end time
* Calculate the time spent on completed tasks
* Display today's completion percentage
* Show completed tasks in a daily summary
* Carry over missed fixed tasks from previous days
* Delete custom tasks
* Live clock
* Responsive design for desktop, tablet, and mobile
* Clean and modern dark-themed interface

## Screenshots

> Add a screenshot of the application here.

```text
![Daily TODO Screenshot](./screenshots/dashboard.png)
```

You can create a `screenshots` folder in the repository and place your screenshot there:

```text
daily-todo/
├── screenshots/
│   └── dashboard.png
├── add_task.php
├── db.php
├── delete_task.php
├── end_task.php
├── index.php
├── schema.sql
├── script.js
├── start_task.php
└── style.css
```

## Technologies Used

### Frontend

* HTML5
* CSS3
* JavaScript

### Backend

* PHP
* MySQL

### Database

* MySQL
* MySQLi

### Development Environment

* XAMPP / Apache
* phpMyAdmin
* Visual Studio Code
* Git & GitHub

## Project Structure

```text
daily-todo/
│
├── add_task.php        # Add a new task
├── db.php              # Database connection
├── delete_task.php     # Delete custom tasks
├── end_task.php        # Complete an active task
├── index.php           # Main application page
├── schema.sql          # Database and table structure
├── script.js           # Live clock functionality
├── start_task.php      # Start a task
├── style.css           # Application styling
└── README.md           # Project documentation
```

## Dependencies

This project does not require any external npm packages or JavaScript frameworks.

### Required

* PHP 7.4+ or a compatible modern PHP version
* MySQL
* Apache
* A modern web browser

### PHP Extension

The project uses PHP's built-in **MySQLi extension** to communicate with the MySQL database.

## Database Setup

The project includes a `schema.sql` file that creates the required database and table.

The database structure includes:

* `id`
* `task_name`
* `task_date`
* `start_time`
* `end_time`
* `status`
* `is_fixed`
* `created_at`

## How to Run Locally

### 1. Install XAMPP

Download and install XAMPP if it is not already installed.

Start:

* Apache
* MySQL

### 2. Clone the Repository

```bash
git clone https://github.com/Hamim-200/daily-todo.git
```

Move into the project directory:

```bash
cd daily-todo
```

### 3. Move the Project to XAMPP

Copy the project folder into the XAMPP `htdocs` directory.

For example on Windows:

```text
C:\xampp\htdocs\daily-todo
```

### 4. Create the Database

Open phpMyAdmin:

```text
http://localhost/phpmyadmin
```

Open the **SQL** tab and run the contents of:

```text
schema.sql
```

This will create the `todo_app` database and the required `tasks` table.

### 5. Check Database Configuration

The default database configuration is:

```php
$host   = "localhost";
$user   = "root";
$pass   = "";
$dbname = "todo_app";
```

If your MySQL configuration is different, update `db.php` accordingly.

### 6. Run the Application

Open the following URL in your browser:

```text
http://localhost/daily-todo/
```

The Daily TODO application should now be running locally.

## How It Works

### Daily Tasks

The application automatically creates predefined tasks for each day.

These include:

* University Study
* Web Development
* AI/ML Learning
* GYM
* Reading Books
* Documentation
* Research Paper
* Projects

### Task Tracking

Each task can move through three states:

```text
Pending → In Progress → Completed
```

When a task is started, its start time is recorded.

When the task is ended, its end time is recorded and the total duration is calculated.

### Progress Tracking

The dashboard calculates the percentage of today's tasks that have been completed and displays it through a progress bar.

### Missed Tasks

Uncompleted fixed tasks from previous days are displayed separately as missed tasks so that unfinished work remains visible.

## Live Demo

Live Demo: **Coming Soon**

> Add your deployed website link here once the project is hosted.

Example:

```text
https://your-domain.com
```

## Relevant Links

* **GitHub Repository:** https://github.com/Hamim-200/daily-todo
* **GitHub Profile:** https://github.com/Hamim-200
* **Live Demo:** Coming Soon

## Future Improvements

Possible future improvements include:

* User authentication
* Task categories
* Task priority levels
* Weekly and monthly statistics
* Task search and filtering
* Edit existing tasks
* Dark/light theme switching
* User-specific task management
* Cloud database support
* Deployment with a production database

## Author

**Kazi Hamim Ahmed**

Engineering Student | Software Developer

GitHub: https://github.com/Hamim-200

---

If you find this project useful, feel free to star the repository.
