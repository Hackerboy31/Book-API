# 📚 Book Management REST API

A simple Node.js + Express REST API to manage a list of books (stored in memory).

## 🔧 Setup Instructions

1. Clone the repository or download the files.
2. Run `npm install` to install dependencies.
3. Start the server: `npm start`.
4. Use Postman or any API testing tool to test the following endpoints.

## 📘 API Endpoints

| Method | Endpoint      | Description              |
|--------|---------------|--------------------------|
| GET    | /books        | Get all books            |
| POST   | /books        | Add a new book           |
| PUT    | /books/:id    | Update book by ID        |
| DELETE | /books/:id    | Delete book by ID        |

### 📥 Sample JSON for POST/PUT
```json
{
  "id": "1",
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald"
}
```

## 🛠 Tech Stack

- Node.js
- Express.js
- Postman (for testing)

## 🎯 Learning Outcomes

- Understanding REST API basics
- CRUD operations
- Express routing
- HTTP methods and status codes
- JSON handling and middleware
