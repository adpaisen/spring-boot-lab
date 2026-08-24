# spring-boot-lab

A small Spring Boot lab project for learning the classic layered architecture — Entity, Repository, Service, Controller — through a simple Task Manager API.

## Tech Stack

- Java 21
- Spring Boot 4.1.1 (Web MVC, Data JPA)
- H2 in-memory database
- Gradle (Kotlin DSL) with the wrapper checked in

## Project Structure

```
src/main/java/com/example/taskmanager/
├── TaskmanagerApplication.java   # entry point
├── Task.java                     # entity (a row in the `task` table)
├── TaskRepository.java           # JpaRepository<Task, Long>
├── TaskService.java              # business logic, injected into the controller
└── TaskController.java           # REST endpoints under /tasks
```

See [Notes.md](Notes.md) for a walkthrough of how the Entity → Repository → Service → Controller chain fits together.

## Project Origin

This project was scaffolded from [Spring Initializr](https://start.spring.io) via its CLI endpoint:

```bash
curl -G https://start.spring.io/starter.zip \
  -d type=gradle-project-kotlin -d language=java -d javaVersion=21 \
  -d groupId=com.example -d artifactId=taskmanager -d name=taskmanager \
  -d packageName=com.example.taskmanager \
  -d dependencies=web,data-jpa,h2 \
  -o starter.zip
```

## Getting Started

Run the app with the Gradle wrapper:

```bash
./gradlew bootRun        # macOS/Linux
gradlew.bat bootRun      # Windows
```

The app starts on `http://localhost:8080`.

## API

| Method | Path     | Description        |
|--------|----------|---------------------|
| GET    | `/tasks` | List all tasks       |
| POST   | `/tasks` | Create a task (JSON body: `{"title": "...", "done": false}`) |

Example:

```bash
curl -X POST http://localhost:8080/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn Spring Boot", "done": false}'

curl http://localhost:8080/tasks
```

## Database

Data is stored in an in-memory H2 database (`taskdb`), reset on every restart. The H2 web console is enabled at:

```
http://localhost:8080/h2-console
```

Use JDBC URL `jdbc:h2:mem:taskdb` to connect.

## Testing

```bash
./gradlew test
```
