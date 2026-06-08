# File Notes App

A simple file-based notes application built with **Node.js**, **Express.js**, and **EJS**. Users can create, view, and rename notes that are stored as files on the server.

## Features

* Create new notes
* View all saved notes
* Open and read note contents
* Rename existing notes
* Simple and lightweight file-based storage
* Server-side rendering with EJS

## Tech Stack

* Node.js
* Express.js
* EJS
* File System (fs) Module
* HTML, CSS, JavaScript

## Project Structure

```
project/
│
├── files/              # Stores all notes as files
├── public/             # Static assets (CSS, JS, Images)
├── views/              # EJS templates
│   ├── index.ejs
│   ├── show.ejs
│   └── edit.ejs
│
├── index.js              # Main server file
├── package.json
└── README.md
```

## Installation

1. Clone the repository:
2. Navigate to the project directory:
3. Install dependencies:

```bash
npm install
```

4. Start the server:

```bash
node app.js
```

The application will run on:

```
http://localhost:3000
```

## Routes

### Home Page

```
GET /
```

Displays all available notes.

### View Note

```
GET /file/:filename
```

Opens and displays the selected note.

### Edit Note Page

```
GET /edit/:filename
```

Displays the rename note page.

### Create Note

```
POST /create
```

Creates a new note file.

### Rename Note

```
POST /edit
```

Renames an existing note.

## How It Works

* Notes are stored as individual files inside the `files` directory.
* The application uses Node.js File System APIs to perform file operations.
* EJS templates dynamically render notes and note content.
* Express handles routing and server-side logic.

## Future Improvements

* Delete notes functionality
* Update note content
* Search notes
* User authentication
* Database integration (MongoDB/PostgreSQL)
* Rich text editor support

## Author

Built with Node.js, Express.js, and EJS as a file-based note management application.
