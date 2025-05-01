# MongoDB  
Use of MongoDB as the database for the project.
## Status  
Approved
## Context  
A database was needed for the project. A NoSQL option was preferred due to the flexibility it offers in handling unstructured data and its seamless integration with Node.js. MongoDB, being a document-based NoSQL database, fits well with our technology stack.
### Alternatives Considered  
* **MongoDB** – Chosen for its native support in JavaScript/Node.js environments, flexible schema design, and active community support.  
* **Firebase** – Considered for its real-time capabilities, but less flexible for complex queries and self-hosting.  
* **CouchDB** – Offers similar document storage but lacks the maturity and community support of MongoDB.
## Decision  
We chose **MongoDB** as the primary database for the project. Given that the backend is written in JavaScript using Node.js, MongoDB offers seamless integration and a flexible, schema-less design that accelerates development.  
In parallel, we decided to use **TypeScript with React** on the frontend. Although some team members have limited experience with TypeScript, it enables a smoother transition from JavaScript while improving code quality and maintainability.
## Consequences  
* Allows scalable and flexible data modeling with a NoSQL approach.  
* Integrates naturally with the Node.js ecosystem, reducing development friction.  
* Improves error detection at compile-time on the frontend thanks to static typing with TypeScript.  
* Maintains compatibility and continuity with the existing JavaScript codebase.  
* Avoids the need for a complete migration to a Java + Spring Boot stack.  
* Some team members may require time to adapt to TypeScript and MongoDB.  
* Encourages a more robust, maintainable, and modern development workflow.
