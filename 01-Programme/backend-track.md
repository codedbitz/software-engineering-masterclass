# Backend Engineering Track

## 1. Track purpose

The Backend Engineering track develops the ability to design, build, test, secure and operate the server-side components of software applications.

Learners should understand how business requirements become application rules, how data is modelled and persisted, how APIs expose application capabilities, and how services are tested and deployed.

## 2. Technology decision

**The Backend language and framework have not yet been formally selected.**

Java with Spring Boot is a candidate for the initial teaching stack, but it should remain a proposal until the programme owner confirms the decision.

The curriculum below is intentionally technology-neutral where possible. Once a stack is selected, a technology-specific roadmap and project templates can be created without changing the overall engineering competencies.

## 3. Competency areas

### 3.1 Programming foundations
Learners should be able to:
- Use variables, data types, expressions and control flow.
- Write functions and organise code into modules.
- Work with collections and appropriate data structures.
- Understand object-oriented programming concepts where relevant.
- Apply encapsulation and separation of responsibilities.
- Handle errors and exceptional conditions.
- Read and reason about unfamiliar code.
- Write clear, maintainable code.

### 3.2 Application design
Learners should be able to:
- Translate requirements into application behaviour.
- Identify entities, services and business responsibilities.
- Separate presentation, business logic and data access concerns.
- Organise code into meaningful layers or modules.
- Apply abstractions where useful.
- Avoid unnecessary coupling and duplication.
- Explain design choices and trade-offs.

### 3.3 Database engineering
Learners should be able to:
- Identify data entities and relationships.
- Create an entity-relationship model.
- Design relational tables.
- Use primary keys, foreign keys and constraints.
- Write SQL queries for CRUD operations.
- Use joins, grouping and aggregation.
- Understand indexes and query performance.
- Apply transactions and understand data consistency.
- Manage schema changes through migrations.
- Understand backup and restore concepts.

PostgreSQL is the proposed relational database for the programme's initial examples, subject to confirmation.

### 3.4 API and service development
Learners should be able to:
- Explain HTTP and REST principles.
- Identify resources and design endpoints.
- Use appropriate HTTP methods and status codes.
- Define request and response structures.
- Implement routing or controllers.
- Separate API handling from business logic.
- Connect services to a database.
- Validate incoming requests.
- Implement pagination, filtering and sorting where relevant.
- Document and test APIs.
- Handle errors consistently.

### 3.5 Business logic and domain rules
Learners should be able to:
- Translate business rules into application logic.
- Enforce rules consistently.
- Handle invalid state transitions.
- Manage transactions where multiple operations must succeed or fail together.
- Avoid placing business rules indiscriminately in controllers or data-access code.
- Test important business scenarios.

### 3.6 Authentication and authorisation
Learners should understand and implement, where appropriate:
- User registration and login.
- Secure password storage using an appropriate password-hashing algorithm.
- Credential verification.
- Session or token-based authentication.
- Role-based or permission-based access control.
- Protection of restricted resources.
- Secure error handling.
- Authentication and authorisation testing.
- Safe handling of secrets and sensitive information.

### 3.7 Testing and reliability
Learners should be able to:
- Write unit tests for business logic.
- Test API endpoints.
- Test database interactions where appropriate.
- Cover positive, negative and boundary cases.
- Test validation and error handling.
- Use test data safely and consistently.
- Interpret failures and investigate defects.
- Understand integration and end-to-end testing.

### 3.8 Security and performance
Learners should develop awareness and practical ability in:
- Input validation and safe data handling.
- Authentication and authorisation weaknesses.
- SQL injection and other relevant application vulnerabilities.
- Secure configuration and secret management.
- Logging without exposing sensitive information.
- Database query optimisation.
- Pagination and resource limits.
- Dependency updates.
- Basic load and performance testing.

### 3.9 Production engineering and deployment
Learners should gain experience with:
- Application configuration by environment.
- Database migrations.
- Building and packaging services.
- Docker and container fundamentals.
- CI/CD pipelines.
- Deployment to an appropriate hosting or cloud environment.
- Application logs and basic monitoring.
- Troubleshooting production-like failures.
- Release and rollback considerations.
- Technical and operational documentation.

## 4. Suggested learning sequence

| Stage | Focus |
|---|---|
| 1 | Programming foundations and problem-solving |
| 2 | Application structure and clean code |
| 3 | SQL and relational database design |
| 4 | HTTP, REST and API development |
| 5 | Business logic and data persistence |
| 6 | Authentication and authorisation |
| 7 | Automated testing, security and performance |
| 8 | Docker, CI/CD, deployment and operations |

This sequence may be adjusted based on entry assessment and the chosen project.

## 5. Project application

Backend learners choose from the same shared project catalogue as Frontend learners.

Each project has a Backend-specific implementation guide covering relevant:
- Domain entities and data relationships.
- Business rules.
- API contracts.
- Validation and error handling.
- Authentication and authorisation.
- Persistence requirements.
- Testing expectations.
- Deployment and documentation requirements.

The Frontend and Backend guides should remain aligned to the same business requirements and user workflows.

## 6. Expected evidence

Depending on the project, evidence may include:
- Working API or service.
- Database schema and migrations.
- Documented endpoints.
- Implemented business rules.
- Authentication and authorisation.
- Automated tests.
- Secure configuration.
- Deployment and operational documentation.
- Ability to explain architecture, data flow and design decisions.
