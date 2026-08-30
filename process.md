# The Spring Boot Build Process

## The 4-layer chain (memorize this)
1. Entity      — the data (@Entity), one object = one table row.
2. Repository  — stores/fetches entities (extends JpaRepository).
3. Service     — the business logic (@Service), calls the repository.
4. Controller  — the HTTP endpoints (@RestController), calls the service.

Wrapped by:  Scaffold (start) and Run & Test (end).
Memory hook: Every Rabbit Shares Carrots.
