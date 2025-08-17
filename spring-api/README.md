# Spring API (User CRUD)

A minimal, production-ready **Spring Boot 3** REST API template with **User** CRUD using **JPA/Hibernate** and an **H2 in-memory DB**.

## Requirements
- Java 17+
- Maven 3.9+

## Run
```bash
mvn spring-boot:run
```
App starts at `http://localhost:8080`

## H2 Console
Visit `http://localhost:8080/h2-console`  
JDBC URL: `jdbc:h2:mem:testdb`

## Endpoints
- `GET /api/users` — list all users
- `GET /api/users/{id}` — get user by id
- `POST /api/users` — create user
- `PUT /api/users/{id}` — update user
- `DELETE /api/users/{id}` — delete user

## Sample cURL
```bash
# Create
curl -X POST http://localhost:8080/api/users   -H "Content-Type: application/json"   -d '{"name":"Rishabh","email":"rishabh@example.com"}'

# List
curl http://localhost:8080/api/users

# Get by ID
curl http://localhost:8080/api/users/1

# Update
curl -X PUT http://localhost:8080/api/users/1   -H "Content-Type: application/json"   -d '{"name":"Rishabh Kumar","email":"rishabh.k@example.com"}'

# Delete
curl -X DELETE http://localhost:8080/api/users/1 -i
```

## Notes
- Uses `spring-boot-starter-validation` with Jakarta validation annotations (`@NotBlank`, `@Email`).
- Returns `404 Not Found` when user is missing.
- Swap H2 for MySQL/PostgreSQL by changing `application.properties`.
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/spring_api
spring.datasource.username=postgres
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
```
