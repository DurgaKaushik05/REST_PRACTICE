# Mini Blog REST Project

A simple RESTful Blog Application built using **Node.js**, **Express.js**, **EJS**, and **Method Override**. This project is designed for learning and practicing REST APIs without using any database.

## Features

* View all blog posts
* Create a new blog post
* View a single blog post
* Edit an existing blog post
* Delete a blog post
* RESTful routing implementation
* UUID for unique blog IDs
* No database required (in-memory data storage)

## Technologies Used

* Node.js
* Express.js
* EJS
* Method Override
* UUID

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
```

2. Navigate to the project folder:

```bash
cd mini-blog
```

3. Install dependencies:

```bash
npm install
```

4. Run the application:

```bash
node index.js
```

5. Open your browser:

```text
http://localhost:8080/posts
```

## REST Routes

| Method | Route           | Description         |
| ------ | --------------- | ------------------- |
| GET    | /posts          | Show all posts      |
| GET    | /posts/new      | Form to create post |
| POST   | /posts          | Create post         |
| GET    | /posts/:id      | View single post    |
| GET    | /posts/:id/edit | Edit form           |
| PATCH  | /posts/:id      | Update post         |
| DELETE | /posts/:id      | Delete post         |

## Project Structure

```text
mini-blog/
│
├── views/
│   ├── index.ejs
│   ├── new.ejs
│   ├── show.ejs
│   └── edit.ejs
│
├── index.js
├── package.json
└── README.md
```

## Learning Outcomes

* Understanding REST APIs
* CRUD Operations
* Route Parameters
* EJS Templating
* Express Middleware
* Method Override

## Author

Durga Kaushik
Post Graduate Student(MCA) | Web Development Learner