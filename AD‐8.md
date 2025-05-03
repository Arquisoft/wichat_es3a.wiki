# Use of Docker as Project Foundation  
Adoption of Docker as the foundational tool for containerization and environment consistency.  
## Status  
Approved  
## Context  
At the start of the project, we needed a standardized way to build, run, and deploy services consistently across different environments and team members’ machines. Docker was proposed as the foundation for the project to encapsulate application environments and dependencies. It aligns with modern DevOps practices and supports scalability and portability, especially in a microservices architecture.  
### Alternatives Considered  
* **Docker** – Chosen for its maturity, extensive documentation, and wide industry adoption. Enables environment consistency and simplifies CI/CD processes.  
* **Podman** – Considered for its daemonless and rootless architecture, but lacked team familiarity and broader ecosystem integration.  
* **Manual setup with local environments** – Rejected due to inconsistency, high onboarding effort, and poor scalability for a microservices-based project.  
## Decision  
We adopted **Docker** as the core tool for containerizing all services and infrastructure components in the project. Each microservice runs in its own container, with Docker Compose used for local orchestration and environment setup. This ensures consistent behavior across development, testing, and production environments.  
## Consequences  
* Guarantees consistent environments across all stages of development.  
* Simplifies onboarding by reducing environment setup to a single command.  
* Enhances reproducibility, isolation, and portability of services.  
* Serves as a foundation for future deployment with container orchestration tools (e.g., Kubernetes).  
