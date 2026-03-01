CodeCraftHub README

Project overview CodeCraftHub is a simple, beginner-friendly REST API built with Node.js and Express. It lets developers track the courses they want to learn by storing course data in a plain JSON file (courses.json). No authentication or databases are required, making it ideal for learning REST API basics and basic data persistence.

Features

    Create, read, update, and delete (CRUD) courses
    Data persisted in a local JSON file (courses.json)
    Auto-incremented id starting from 1
    Required fields validation and basic error handling
    Created_at timestamp auto-generated
    Simple, beginner-friendly project structure and well-commented code (in the actual app)

Project structure (suggested)

    app.js // Main Express application (API server)
    courses.json // JSON data store (created automatically if missing)
    package.json // Project metadata and dependencies
    README.md // This file
    (optional) routes/ // If you want to modularize later (not required for this simple setup)

Installation Prerequisites:

    Node.js (LTS version recommended)

Steps:

    Clone or download the project.
    Open a terminal in the project directory.
    Install dependencies:
        npm install
    Start the server:
        npm start
        The server will run on port 5000 by default.

How to run the application

    Start the server:
        npm start
    The API will be available at:
        http://localhost:5000/api/courses

Notes:

    If courses.json does not exist, the app will create it automatically on first run.
    No authentication is required or implemented.

API Endpoint Documentation

Base URL

    http://localhost:5000

Endpoints

    Create a new course

    POST /api/courses
    Description: Add a new course to track
    Request body (JSON): { "name": "Introduction to JavaScript", "description": "Learn the basics of JavaScript and DOM manipulation.", "target_date": "2026-06-30", "status": "Not Started" // one of: "Not Started", "In Progress", "Completed" }
    Required fields: name, description, target_date (YYYY-MM-DD), status
    If successful:
        Status: 201 Created
        Response body: the created course object, including auto-generated id and created_at
    Basic error cases:
        400 Bad Request if required fields are missing or invalid (e.g., invalid date format, invalid status)
        500 Internal Server Error for file read/write issues

    Get all courses

    GET /api/courses
    Description: Retrieve all courses
    Response: 200 OK
        Example: [ { "id": 1, "name": "Introduction to JavaScript", "description": "Learn the basics of JavaScript and DOM manipulation.", "target_date": "2026-06-30", "status": "Not Started", "created_at": "2026-03-01T12:00:00.000Z" }, ... ]

    Get a specific course

    GET /api/courses/:id
    Description: Retrieve a single course by id
    Path parameters:
        id: numeric course id
    Response:
        200 OK with the course object, e.g. { "id": 1, "name": "Introduction to JavaScript", "description": "Learn the basics of JavaScript and DOM manipulation.", "target_date": "2026-06-30", "status": "Not Started", "created_at": "2026-03-01T12:00:00.000Z" }
    Error cases:
        404 Not Found if the course does not exist
        400 Bad Request if the id is invalid

    Update a course

    PUT /api/courses/:id
    Description: Update an existing course
    Path parameters:
        id: numeric course id
    Request body (JSON) can include any of the fields: { "name": "Updated Course Name", "description": "Updated description", "target_date": "2026-07-15", "status": "In Progress" }
    Required fields:
        At least one updatable field must be provided
        If provided fields are invalid (e.g., invalid date format, invalid status), return 400
    Response:
        200 OK with the updated course object
    Error cases:
        404 Not Found if the course does not exist
        400 Bad Request for validation errors
        500 Internal Server Error for file I/O issues

    Delete a course

    DELETE /api/courses/:id
    Description: Remove a course from the store
    Path parameters:
        id: numeric course id
    Response:
        200 OK with a message or the deleted course
        Or 204 No Content if you prefer
    Error cases:
        404 Not Found if the course does not exist
        500 Internal Server Error for file I/O issues

Error handling conventions

    Missing required fields
        400 Bad Request with a message like { "error": "Missing required field: name" }
    Course not found
        404 Not Found with a message like { "error": "Course not found" }
    Invalid status values
        400 Bad Request with a message like { "error": "Invalid status. Allowed: Not Started, In Progress, Completed" }
    File read/write errors
        500 Internal Server Error with a message like { "error": "Failed to read/write data store" }

Data storage details

    Data is stored in a single JSON file named courses.json at the project root.
    Each course object schema: { "id": 1, "name": "Course name", "description": "Course description", "target_date": "YYYY-MM-DD", "status": "Not Started" // or "In Progress" / "Completed" "created_at": "2026-03-01T12:00:00.000Z" }
    The id field auto-increments starting from 1. When the app starts, it reads courses.json to determine the next id.
    If the file doesn't exist, the app creates an empty array and the file on the first write.

Troubleshooting

    Server won’t start or port is in use
        Ensure no other process is using port 5000
        Kill conflicting process or change the port in app.js (if you modify the code)
    File read/write errors
        Check file permissions in the project directory
        Ensure courses.json is writable by the running user
    Validation errors (invalid date, invalid status)
        Ensure target_date is in YYYY-MM-DD format (e.g., 2026-12-31)
        Ensure status is one of: Not Started, In Progress, Completed
    Data loss or corrupted courses.json
        Keep a backup of courses.json
        On startup, the app will initialize an empty array if the file is invalid or unreadable (with an error logged)

Example workflows

Create a new course curl -X POST http://localhost:5000/api/courses
-H "Content-Type: application/json"
-d '{"name":"Learn Node.js","description":"Fundamentals of Node.js and Express","target_date":"2026-04-20","status":"Not Started"}'

Get all courses curl -X GET http://localhost:5000/api/courses

Get a specific course curl -X GET http://localhost:5000/api/courses/1

Update a course curl -X PUT http://localhost:5000/api/courses/1
-H "Content-Type: application/json"
-d '{"name":"Learn Node.js and Express","status":"In Progress","target_date":"2026-04-25"}'

Delete a course curl -X DELETE http://localhost:5000/api/courses/1

Notes

    The API design follows typical REST conventions. If you later decide to support multiple environments, you can extend the README with a .env configuration and different start scripts (e.g., npm run start:dev).

Enjoy building your learning goal tracker with CodeCraftHub!

If you’d like, I can tailor the README to match the exact behavior of your app.js (for example, if you used a different error response format or slightly different endpoint behavior).