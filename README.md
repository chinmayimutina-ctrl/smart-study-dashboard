# Smart Study & Task Dashboard

**Unit 1, Week 2.** The goal is to turn the Week 1 static page into a working app: manage study tasks, keep notes, and request AI study help through a secure proxy.

## Features

- **Tasks (CRUD):** add, edit, complete and delete tasks with a due date and priority
- **Filters:** All / Pending / Completed tabs, a priority filter and instant search
- **Progress:** completion donut and pending-by-priority bars that update on every change
- **Persistence:** tasks and notes are kept in the browser's `localStorage` and survive a refresh
- **AI Study Assistant:** Summarize, Quiz and Study Plan modes, with loading and error handling
- **Responsive:** three columns on desktop, one column on a 375px phone

## How to run

Open `index.html` in a browser, or use the Live Server extension in VS Code. There is nothing to install.

## Screenshots

### Desktop

![Dashboard on desktop](Chinmayi-Week02-Desktop.png)

### Mobile (375px)

![Dashboard at 375px wide](Chinmayi-Week02-375px.png)

## Tech used

- HTML, CSS and JavaScript (ES6+), with no frameworks
- `localStorage` for saving tasks and notes
- `fetch` to a secure proxy at `/api/ai/chat`. No API key is stored in this code.

## About the AI demo fallback

The AI assistant needs the instructor's proxy. When the proxy is not reachable, including on GitHub Pages, the app shows a message labelled **"Demo fallback"**. That text is produced by simple JavaScript in the page. It is not an AI response.
