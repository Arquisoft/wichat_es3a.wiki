# TypeScript & React  
Use of TypeScript with React in the project's frontend.
## Status  
Approved
## Context  
A programming language was needed for frontend development. A statically typed language was preferred over a dynamically typed one to improve maintainability, scalability, and early error detection during development.
### Alternatives Considered  
* **TypeScript with React**  
* **Html with swig**  
## Decision  
Since the initial code in the repository was written in JavaScript with React we chose to use **TypeScript with React**.  
Although some team members lack extensive experience with TypeScript, this choice allows for an easier transition from JavaScript and avoids the need for a complete migration to a Java + Spring Boot stack, which would be more time-consuming and complex.
## Consequences  
* Improves error detection at compile-time thanks to static typing.  
* Maintains compatibility and continuity with the existing codebase.  
* Avoids using Spring annotations and configuration on the frontend.  
* Some team members may face a learning curve when adapting to TypeScript.  
* Encourages a more robust and maintainable codebase in the long term.
