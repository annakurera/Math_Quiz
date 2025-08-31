# Math_Quiz
Math Quiz Backend Server
This is the backend server for a math quiz application, built using Node.js and Express. It manages user data, updates scores, and serves a dynamic leaderboard. The server uses a MySQL database for persistent storage.

Features
User Management: Allows new users to sign up with a unique username.

Score Tracking: Updates a user's score only if their new score is higher than their previous high score.

Dynamic Leaderboard: Fetches and returns a list of the top 10 highest-scoring users.

Robust Error Handling: Provides clear error messages for issues like duplicate usernames or invalid requests.

Technologies Used
Node.js: The JavaScript runtime environment.

Express.js: A fast, unopinionated, minimalist web framework for Node.js.

MySQL: The relational database used to store user and score data.

mysql2: A powerful MySQL client for Node.js.

body-parser: Node.js body parsing middleware.

Getting Started
Prerequisites
You need to have the following installed on your machine:

Node.js (v14 or higher)

MySQL

1. Database Setup
First, create the database and the users table in your MySQL server. You can use the provided SQL query:

CREATE DATABASE math_quiz;

USE math_quiz;

CREATE TABLE `users` (
  `name` VARCHAR(255) NOT NULL,
  `username` VARCHAR(50) NOT NULL UNIQUE,
  `contact_number` VARCHAR(20),
  `score` INT NOT NULL DEFAULT 0,
  PRIMARY KEY (`username`)
);



2. Installation
Clone this repository and install the dependencies:

git clone <your-repo-url>
cd math-quiz-backend
npm install



3. Configuration
Open the server.js file and update the database connection details with your MySQL credentials:

const pool = mysql.createPool({
  host: 'localhost',
  user: 'your_mysql_username',
  password: 'your_mysql_password',
  database: 'your_database_name',
  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0
});



4. Running the Server
Start the server using the following command:

node server.js



The server will now be running at http://localhost:3000.

API Endpoints
The server exposes the following RESTful API endpoints:

1. POST /api/users/signup
Purpose: Creates a new user in the database.

Request Body:

{
  "name": "John Doe",
  "username": "johndoe",
  "contactNumber": "1234567890"
}



Success Response: HTTP 201

{
  "message": "User created successfully."
}



Error Response: HTTP 409 (Username already exists)

{
  "error": "Username already exists. Please choose a different one."
}



2. PUT /api/users/:username/score
Purpose: Updates the user's score if the new score is higher than the current one.

URL Parameter: :username (e.g., /api/users/johndoe/score)

Request Body:

{
  "score": 150
}



Success Response: HTTP 200

{
  "message": "Score updated successfully.",
  "newScore": 150
}



3. GET /api/leaderboard
Purpose: Retrieves the top 10 users with the highest scores.

Success Response: HTTP 200

[
  { "name": "Alice", "username": "alice", "score": 250 },
  { "name": "Bob", "username": "bob", "score": 220 },
  ...
]



Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

License
This project is licensed under the MIT License - see the LICENSE.md file for details.
