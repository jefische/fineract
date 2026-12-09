Act as a senior software architect and open-source maintainer.

Do not modify any files. Do not make assumptions. Explore the actual codebase, inspect its Git history, and explain the architecture using evidence from the source code.

# 1. Repository overview

Explain:
- What problem does this project solve?
- What does the application actually do?
- What are its main technologies and frameworks?
- Is it a monolith, microservices architecture, library, CLI, framework, or something else?
- What are its major modules and their responsibilities?

Start with a concise explanation that a new contributor can understand.

# 2. Folder and file structure

Create a map of the important directories and explain what each one does.

For every important folder, identify:
- Its responsibility.
- Important files inside it.
- How it connects to other folders.
- Which parts are core business logic, infrastructure, API, persistence, configuration, and testing.

Do not explain every generated or irrelevant file. Focus on files that matter when developing and debugging the project.

# 3. Application entry points

Identify all important entry points:
- Application startup.
- Main classes and bootstrap configuration.
- REST API controllers or route definitions.
- Authentication and authorization.
- Background jobs, event listeners, scheduled tasks, message consumers, and CLI entry points, if present.

For each entry point, provide the exact file path, class/method name, and current line numbers.

# 4. Architecture diagram

Generate Mermaid diagrams showing:

A. High-level architecture:
- Client / external systems.
- API or application entry points.
- Business/service layer.
- Domain layer.
- Repositories / data access.
- Database and external integrations.

B. Request lifecycle:
Show how a typical HTTP request travels through the application.

C. Database interaction:
Show how data moves from the API to the database and back.

Use actual class names, modules, and components discovered in this repository. Do not invent components.

# 5. Trace a complete user login — file by file

This is especially important.

Trace what happens when a user logs in, from the initial HTTP request until the authenticated response is returned.

Follow the actual implementation in execution order:

1. Login endpoint / route.
2. Request DTO and validation.
3. Controller.
4. Authentication or application service.
5. User lookup.
6. Repository / DAO / database query.
7. Password verification or external identity provider.
8. Token/session generation.
9. Security context or authentication state.
10. Response DTO and HTTP response.

For every step provide:

| Step | File path | Class / method | Line numbers | What happens |
|---|---|---|---|---|

Also explain:
- Which database tables are accessed.
- Which SQL queries or ORM methods are involved.
- How passwords are verified.
- How JWT/session handling works, if applicable.
- How authentication failures are handled.
- How subsequent authenticated requests are validated.

If login is delegated to an external identity provider, trace the actual integration instead.

If the project does not implement user login, explain the closest equivalent authentication flow rather than inventing one.

# 6. Trace one normal business API request

Choose a representative API endpoint and trace it end to end:

HTTP request
→ routing/controller
→ validation
→ service/business logic
→ domain objects
→ repository/DAO
→ database
→ response mapping
→ HTTP response.

Show the actual files, methods, and line numbers at each stage.

Explain where transactions begin and end, where exceptions are handled, and where authorization checks happen.

# 7. Database architecture

Explain:
- Database technology and configuration.
- Schema and migration locations.
- Important tables/entities.
- Entity relationships.
- Repository and DAO patterns.
- ORM/query-building approach.
- Transaction management.
- Connection pooling.
- How database migrations are executed.

Provide an ER diagram for the most important entities if the relationships can be established from the code.

# 8. Git history: understand WHY the code exists

Do not just explain what the code does. Investigate why it was introduced.

For important files and classes:
- Use `git log`.
- Use `git blame`.
- Inspect relevant commits using `git show`.
- Examine related PRs/issues if accessible.
- Identify the original author and commit date where available.
- Explain the problem or requirement that motivated the change.
- Identify whether subsequent commits modified or corrected the original implementation.

Prioritize:
- Application startup.
- Authentication.
- Core business services.
- Database access.
- Important architectural abstractions.

Clearly distinguish confirmed historical evidence from your interpretation. Never invent a reason for a code change.

# 9. Testing architecture

Explain:
- Unit tests.
- Integration tests.
- API tests.
- Database tests.
- Test fixtures and factories.
- How to run focused tests.
- How to run the complete test suite.
- How to run the application locally.

Identify the most useful tests to read before changing core functionality.

# 10. Contribution guide

Explain how a new contributor should work in this repository:

- Build and setup instructions.
- Branching conventions.
- Code formatting and linting.
- Test requirements.
- Commit conventions.
- Pull request process.
- Important contribution guidelines.
- Areas where a new contributor can safely start.

Identify 5 good starter areas or issues based on actual repository structure and contribution history, if available.

# 11. Final deliverables

Present the results in this order:

1. Project explained in plain English.
2. Folder structure map.
3. Entry points.
4. High-level architecture diagram.
5. Request lifecycle diagram.
6. Complete login trace with file paths and line numbers.
7. Normal API-to-database trace.
8. Database/ER diagram.
9. Git history and architectural decisions.
10. Testing guide.
11. Local development guide.
12. Contribution roadmap.

# Important investigation rules

- Explore the repository before explaining it.
- Use actual code, not assumptions based on folder names.
- Always provide file paths and line numbers for implementation claims.
- Verify line numbers against the current checkout.
- Use Git history to explain WHY, not just WHAT.
- If Git history or remote PR information is unavailable, explicitly say so.
- Distinguish verified facts, reasonable inferences, and unknowns.
- Do not claim that a component exists unless you locate it.
- Avoid overwhelming explanations of generated code and dependencies.
- Keep diagrams readable and use Mermaid.
- Do not modify files, create documentation, install dependencies, commit, or push anything.

Start with repository reconnaissance. Then investigate the architecture and execution flows. Do not stop at the README.
