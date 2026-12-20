# StudyStart JYU – Secured REST API

A **Java REST API (JAX-RS)** with authentication and authorisation, built as a team project for TIES4560 at the University of Jyväskylä.

## Features
- **User registration** with credential storage.
- **Basic Authentication.**
- **JWT authentication:** `POST /studystart/api/auth/login` returns a Bearer token, which is used in the `Authorization` header of later requests.
- **Role-based access control (RBAC)** with `@RolesAllowed`, `@PermitAll` and `@DenyAll`.
- A custom security filter and security context (`AuthenticationFilter`, `JwtUtil`, `CustomSecurityContext`).
- Document resources with upload.

## Project structure
```
src/main/java/com/studystart/jyu/
├── config/      # application configuration
├── models/      # User, Document, AuthRequest/Response, …
├── resources/   # AuthResource, UserResource, DocumentResource, DocumentUploadResource
├── security/    # AuthenticationFilter, JwtUtil, Role, security context
└── services/    # UserService, DocumentService
```
Postman collections for registration, authentication and documents are included.

## How to run
```bash
mvn clean package
```
Deploy the `.war` to Tomcat and open `http://localhost:8080/studystart/`. Use the Postman collections to register, log in and call protected endpoints.

## Team
Mohammad Sayeem Sadat Hossain, Kateryna Chukhrai, Marta-Sofiya Klakovych, Rakibul Hasan Remon and [Mushfiqul Islam Chowdhury](https://github.com/mushfiqulIslam).

## Skills
Java · JAX-RS · JWT · Basic Auth · RBAC · API security · Maven · Postman

## Author
**Mohammad Sayeem Sadat Hossain** · MSc Artificial Intelligence, University of Jyväskylä · [GitHub](https://github.com/mohammadsayeemsadathossain)
