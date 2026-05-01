# To-Do List Web Application

## Project Overview

A simple, web‑based **to‑do list** application that allows users to manage their tasks directly in the browser. The app provides a clean, responsive UI where tasks can be added, marked as complete, and removed. All data is persisted locally so the list remains intact across page reloads.

## Features

- **Add Tasks** – Quickly create new to‑do items.
- **Complete Tasks** – Mark tasks as done with a single click.
- **Delete Tasks** – Remove tasks you no longer need.
- **Persistence** – Tasks are saved in the browser’s `localStorage`, keeping your list intact between sessions.
- **Responsive UI** – Works well on desktop, tablet, and mobile devices.

## Tech Stack

- **HTML5** – Structure of the application.
- **CSS3** – Styling and responsive layout.
- **JavaScript (ES6+)** – Core functionality, DOM manipulation, and data persistence.

## Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```
2. **Open the application**
   - Locate the `index.html` file in the project root.
   - Open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari).
   - No additional server or build steps are required.

## Usage Guide

1. **Add a Task**
   - Type your task description into the input field at the top.
   - Press **Enter** or click the **Add** button.
   - The new task appears in the list below.

2. **Complete a Task**
   - Click the checkbox next to a task to toggle its completion status.
   - Completed tasks are visually distinguished (e.g., strikethrough).

3. **Delete a Task**
   - Click the **Delete** (✖) button on the right side of a task to remove it permanently.

All changes are automatically saved to `localStorage`.

## Contributing

Contributions are welcome! If you’d like to improve the project, feel free to fork the repository, make your changes, and submit a pull request. Please ensure any new features follow the existing coding style and include appropriate documentation.
