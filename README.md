# Student REST API

## Overview
A REST API built using Node.js, Express.js and MongoDB to manage student records.

## Features
- Create student records
- Retrieve all students
- Retrieve a student by ID
- Update student details
- Delete student records
- MongoDB database integration

## Technology Stack
- Node.js
- Express.js
- MongoDB
- Mongoose

## Prerequisites
- Node.js and npm
- MongoDB

## Installation

1. Clone the repository.
2. Install dependencies:

   npm install

3. Create a `.env` file in the project root:

   MONGO_URI=your_mongodb_connection_string
   PORT=3000

## Run the Project

Start the server:

   node server.js

The API runs at http://localhost:3000

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /students | Get all students |
| GET | /students/:id | Get student by ID |
| POST | /students | Create a student |
| PUT | /students/:id | Update a student |
| DELETE | /students/:id | Delete a student |

## Testing
Test the API using Postman or Thunder Client.

## Security
Environment variables are stored in `.env`, which is excluded from Git using `.gitignore`.
