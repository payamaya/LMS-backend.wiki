# Authentication & Authorization

## Authentication Flow
- **JWT Tokens**: Used for stateless authentication. After logging in, the user receives a token to authenticate future API requests.

## Authorization
- **Role-based Access Control (RBAC)**:
  - **Teachers**: Can create and manage courses, upload materials, and grade assignments.
  - **Students**: Can enroll in courses, download materials, and submit assignments.

## Security Considerations
- **Password Hashing**: Passwords are securely hashed using industry-standard algorithms.
- **SSL/TLS**: All communications are secured with HTTPS to prevent data interception.
