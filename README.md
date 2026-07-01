# Todo App

A simple and polished React + Vite todo application for managing daily tasks. This project demonstrates core React concepts such as state management, component composition, event handling, conditional styling, and list rendering in a clean and beginner-friendly way.

## Overview

Todo App is a single-page application where users can:
- add new tasks,
- mark tasks as completed or incomplete,
- delete tasks,
- view a live summary of completed and total tasks.

The interface is built with React components and CSS modules, making the project easy to read, extend, and learn from.

## Features

- Add a new todo item using a form input and submit button
- Toggle a todo between completed and active states
- Delete a todo from the list
- Display a footer summary showing:
  - completed todos
  - total todos
- Keep the task list visually organized with styled components
- Sort todos so incomplete tasks appear first and completed ones appear later

## Tech Stack

- React 19
- Vite
- CSS Modules
- ESLint

## Project Structure

```text
todoapp/
├── index.html
├── package.json
├── vite.config.js
├── eslint.config.js
├── README.md
└── src/
    ├── App.jsx
    ├── App.css
    ├── main.jsx
    └── components/
        ├── Form.jsx
        ├── Header.jsx
        ├── Footer.jsx
        ├── Todo.jsx
        ├── TodoList.jsx
        ├── TodoItem.jsx
        ├── form.module.css
        ├── header.module.css
        ├── footer.module.css
        ├── todolist.module.css
        ├── todoitem.module.css
```

## Component Overview

### App
The root component that renders the main layout of the application.

### Header
Displays the title of the app: "My Todo List".

### Todo
The main container component that manages the todo list state using React's `useState` hook.

### Form
Provides the input field and add button. When the user submits a todo, it creates a new todo object and adds it to the list.

### TodoList
Renders the list of todos and sorts them so incomplete tasks appear before completed ones.

### TodoItem
Represents each individual todo item. It supports:
- clicking the todo text to mark it complete/incomplete,
- clicking the delete button to remove the item.

### Footer
Shows the summary of completed todos and total todos.

## How the App Works

The application uses a central state array of todo objects. Each todo is stored as an object with:
- `name`: the task text
- `done`: a boolean value indicating completion status

### Flow

1. The user types a task into the input field.
2. Pressing the Add button creates a todo object and adds it to the list.
3. The user can click a task to mark it completed.
4. The user can delete a task with the X button.
5. The footer updates automatically based on the current list state.

## Installation

Follow these steps to run the project locally:

```bash
git clone <repository-url>
cd todoapp
npm install
```

## Running the Project

Start the development server:

```bash
npm run dev
```

Then open the provided local URL in your browser.

## Available Scripts

```bash
npm run dev     # start the Vite development server
npm run build   # build the project for production
npm run preview # preview the production build locally
npm run lint    # run ESLint checks
```

## Usage

1. Open the app in your browser.
2. Enter a task in the input field.
3. Click Add to create the todo.
4. Click the todo text to mark it complete or incomplete.
5. Click the X button to remove the todo.

## Styling

The app uses CSS Modules for component-level styling, which keeps styles scoped and organized. The main application-level styling is handled in `src/App.css`.

## Notes

- This app stores todos in React state, so data is temporary and will be lost on page refresh.
- The project is intentionally lightweight and is ideal for learning React fundamentals.

## Future Improvements

Potential enhancements for this project include:
- localStorage persistence so todos survive refreshes,
- editing existing todo items,
- filtering todos by status,
- adding due dates or priorities,
- dark mode support.

## License

This project is open for educational and personal use.
