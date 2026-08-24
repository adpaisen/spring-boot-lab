# **Spring Boot Step by Step**

## The Complete Build: Entity, Repository, Service, Controller

#### **The 4-layer chain: Entity → Repository → Service → Controller**

- **Entity** → the data (a table row)
- **Repository** → stores and fetches entities
- **Service** → the business logic
- **Controller** → the HTTP endpoints

A memory hook: **E**very **R**abiit **S**hares **C**arrots → **E**ntity, **R**epository, **S**ervice, **C**ontroller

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