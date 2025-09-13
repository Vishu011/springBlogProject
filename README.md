# Blog Backend (Spring Boot)

## What this project contains
- Spring Boot REST API for a simple Blog (CRUD: create, read, update, delete)
- MySQL connection (configure credentials in `application.properties`)
- OAuth2 login example (GitHub) — configure client-id and client-secret
- JUnit tests for repository, service and controller layers
- Zip archive generated for you

## Quick setup
1. Install JDK 17 and Maven.
2. Create a MySQL database, e.g. `blogdb`.
   ```
   CREATE DATABASE blogdb;
   ```
3. Update `src/main/resources/application.properties` with your MySQL credentials.
4. (Optional) Register an OAuth App on GitHub and set `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET`
   either as environment variables or in `application.properties`.
5. Run the app:
   ```
   mvn spring-boot:run
   ```
6. Run tests:
   ```
   mvn test
   ```

## Endpoints
- `GET /api/blogs` — list all blogs (public)
- `GET /api/blogs/{id}` — get blog by id (public)
- `POST /api/blogs` — create blog (requires authentication)
- `PUT /api/blogs/{id}` — update blog (requires authentication)
- `DELETE /api/blogs/{id}` — delete blog (requires authentication)

## Notes about OAuth
This project uses **OAuth2 login** (client-side browser flow) as an example. To use it:
- Create an OAuth app on GitHub (or another provider) and set the client id/secret.
- For API clients that call the REST endpoints (e.g., mobile apps), you will typically use
  an access token or a separate OAuth flow (this example focuses on server-side login).
