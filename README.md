# To-Do Web App

A simple, responsive task manager built with **HTML5, CSS3 and vanilla JavaScript**. It helps organise everyday tasks and saves them in the browser, without requiring an account or backend.

## Features

- Add tasks using the button or Enter key
- Mark tasks as pending or completed
- Edit task names or delete tasks
- View pending and completed task counts
- See task creation and completion times
- Save tasks automatically with browser `localStorage`
- Switch between light and dark themes
- Keep the selected theme after refreshing the page
- Responsive layout for desktop and mobile screens

## Run Locally

No installation is required.

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in a modern web browser.

## Project Structure

```text
todo-app/
├── index.html
├── style.css
├── script.js
└── README.md
```

## How It Works

The app stores tasks in a JavaScript array. Each task includes an ID, task text, completion status, and timestamps. Changes are saved to browser `localStorage), so tasks remain available after a page refresh in the same browser.

The theme preference is stored separately. Choose Light mode or Dark mode from the top of the page, or leave the setting untouched to follow the device's appearance preference.

Task text is added using DOM text nodes rather than being interpreted as HTML.

## Technologies

- HTML5
- CSS3
- Vanilla JavaScript (ES6+)
- Browser Web Storage API

## Learning Outcomes

Practiced DOM manipulation, event handling, array methods, browser storage, theme preferences, and responsive styling.

## Author

**Shaik Faisal** · [GitHub](https://github.com/faisalshaik78)
