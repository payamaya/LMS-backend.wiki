# Database Design

## Database Schema
- The LMS backend uses SQL Server to store data such as users, courses, modules, and assignments.
- **Key Tables**:
  - **Users**: Stores user details (teachers and students).
  - **Courses**: Stores information about courses created by teachers.
  - **Modules**: Sub-units of courses, containing assignments and materials.
  - **Assignments**: Stores assignment details and submissions from students.

![ER Diagram](link-to-erd) ``MUST LINKTO THE ER-DIAGRAM``

## Relationships
- **Users -> Courses**: One teacher can create multiple courses.
- **Courses -> Modules**: A course can contain multiple modules.
- **Modules -> Assignments**: Each module may have multiple assignments.
