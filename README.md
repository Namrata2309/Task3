# Book Management REST API

A simple REST API built with Node.js and Express to manage a list of books. This project implements basic CRUD (Create, Read, Update, Delete) operations using in-memory storage.

## Features

- Get all books
- Add a new book
- Update existing book
- Delete a book
- In-memory data storage
- JSON-based communication

## Prerequisites

- Node.js (Latest LTS version)
- VS Code (or any preferred code editor)
- Postman (for testing API endpoints)

## Installation

1. Clone this repository or download the code
2. Install dependencies:
```bash
npm install
```

## Running the Server

Start the server using:
```bash
node server.js
```

The server will run on `http://localhost:3000`

## API Endpoints

### GET /books
- Returns all books
- Response: Array of book objects

### POST /books
- Creates a new book
- Request body should contain:
```json
{
    "title": "Book Title",
    "author": "Author Name"
}
```
- Response: Created book object with ID

### PUT /books/:id
- Updates a book by ID
- Request body should contain (all fields optional):
```json
{
    "title": "Updated Title",
    "author": "Updated Author"
}
```
- Response: Updated book object

### DELETE /books/:id
- Deletes a book by ID
- Response: Message confirming deletion and deleted book object

## Testing with Postman

1. Open Postman
2. Import the following endpoints:
   - GET http://localhost:3000/books
   - POST http://localhost:3000/books
   - PUT http://localhost:3000/books/:id
   - DELETE http://localhost:3000/books/:id
3. For POST and PUT requests, set the body to raw JSON

## Sample Data Structure

Books are stored in the following format:
```json
{
    "id": 1,
    "title": "The Alchemist",
    "author": "Paulo Coelho"
}
```

## Error Handling

- Returns 404 if book not found for PUT and DELETE operations
- Returns 201 for successful creation of new books
- Returns appropriate HTTP status codes for success/failure
