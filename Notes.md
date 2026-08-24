# **Spring Boot Step by Step**

## The Complete Build: Entity, Repository, Service, Controller

#### **The 4-layer chain: Entity → Repository → Service → Controller**

- **Entity** → the data (a table row)
- **Repository** → stores and fetches entities
- **Service** → the business logic
- **Controller** → the HTTP endpoints

A memory hook: **E**very **R**abbit **S**hares **C**arrots → **E**ntity, **R**epository, **S**ervice, **C**ontroller

## Layer 0: The Application entry point
- wires everything together and starts the embedded server.

- `@SpringBootApplication` on `TaskmanagerApplication` turns on auto-configuration and component scanning, so Spring finds `@Entity`, `@Service`, and `@RestController` classes in the package automatically. `SpringApplication.run(...)` in `main` boots the whole thing — embedded Tomcat, the datasource, everything.

## Configuration: application.properties
- tells Spring how to connect to the database, not part of the 4-layer chain but what makes Layer 1 (the Entity) actually persist.

- `spring.datasource.url=jdbc:h2:mem:taskdb` — an in-memory H2 database, wiped on every restart.
- `spring.jpa.hibernate.ddl-auto=update` — Hibernate creates/updates the table schema from the `@Entity` classes automatically. Fine for a lab, risky for production (prefer migrations like Flyway/Liquibase there).
- `spring.h2.console.enabled=true` — exposes a web UI at `/h2-console` to browse the database directly.

## Layer 1: The Entity
- is a java class mapped to a database table — one object is one row.

- Step 1 of the chain: @Entity models the data. @Entity marks the class as a database table; @Id + @GeneratedValue make id an auto incrementing primary key. The fields (title, done) become columns. Every resource you ever build starts here — decide what the thing is.

## Layer 2: The Repository
- saves and fetches entities — and Spring writes it for you.

- Step 2 of the chain: JpaRepository gives you CRUD for free. By extending JpaRepository<Task, Long> (the entity type and its id type), you instantly get save, findAll, findById, deleteById, and more — no implementation to write. This interface is your data-access layer. It is the shortest file you will write and one of the most powerful.

## Layer 3: The Service
- holds the business logic and calls the repository.

- Step 3 of the chain: @Service is where logic lives. @Service registers the class so Spring can inject it. Notice the constructor injection. Spring sees TaskService needs a TaskRepository and hands one in automatically. Controllers stay thin by delegating to the service; today the method just pass through, but this is where rules (validation, calculations) will go.

## Layer 4: The Controller
- exposes the service over HTTP.

- Step 4 of the chain: @RestController exposes the endpoints. @RestController + @RequestMapping("/tasks") map HTTP request to methods: @GetMapping lists tasks, @PostMapping with @RequestBody creates one from JSON. The request flows Controller → Service → Repository → database and back.

## What's next
- Currently only "list all" and "create" are wired up end-to-end, even though `JpaRepository` already gives the repository `findById`, `deleteById`, and more for free. Good next exercises:
  - `GET /tasks/{id}` → `service.findById(id)` → `repository.findById(id)`
  - `PUT /tasks/{id}` → update an existing task's fields
  - `DELETE /tasks/{id}` → `repository.deleteById(id)`
- None of the layers validate input yet (e.g. an empty `title`). That's normally handled with `@Valid` + Bean Validation annotations on the entity/DTO, checked in the controller layer.