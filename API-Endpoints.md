# API Endpoints

## Authentication
- `POST /api/auth/login`: Logs in users and returns a JWT token.

## Courses
- `GET /api/courses`: Retrieves the list of courses.
- `POST /api/courses`: Allows teachers to create a new course.

## Assignments
- `GET /api/assignments`: Fetches assignments for a student.
- `POST /api/assignments`: Allows students to submit an assignment.

## Error Handling
- **HTTP 400**: Bad request (invalid data).
- **HTTP 401**: Unauthorized access (invalid JWT token).
- **HTTP 404**: Resource not found (e.g., assignment not found).
