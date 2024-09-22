# Backend Overview

## Project Structure
- **Controllers**: Handle incoming HTTP requests and route them to appropriate services (e.g., `CourseController`, `AssignmentController`).
- **Services**: Contain business logic for course management, assignment grading, etc.
- **Repositories**: Responsible for data access and interaction with the SQL Server database using Entity Framework.

## Key API Endpoints
- `POST /api/auth/login`: Authenticates users (teachers/students).
- `GET /api/courses`: Fetches the list of available courses.
- `POST /api/assignments`: Allows students to submit assignments.
