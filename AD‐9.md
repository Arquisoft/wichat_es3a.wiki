# Use of GitHub Actions for CI/CD  
Adoption of GitHub Actions as the platform for continuous integration and continuous deployment.  
## Status  
Approved  
## Context  
The project was initialized from a base template that already included predefined workflows using GitHub Actions. The team needed an integrated CI/CD solution that supports automation of tests, builds, and deployments. GitHub Actions, being native to the GitHub ecosystem, provides seamless integration with the repository and requires minimal additional tooling.  
### Alternatives Considered  
* **GitHub Actions** – Chosen due to its presence in the project template, native integration with GitHub, and sufficient capabilities for CI/CD pipelines.  
* **GitLab CI/CD** – Considered for its powerful pipeline syntax and features, but not applicable since the project is hosted on GitHub.  
* **Jenkins** – Known for its flexibility and plugins, but introduces overhead in setup, maintenance, and infrastructure management.  
## Decision  
We decided to continue using **GitHub Actions** as the primary CI/CD tool for the project. Since workflows were already defined in the base template, this decision enabled the team to maintain momentum without switching platforms or rewriting existing automation. GitHub Actions handles automated testing, building Docker images, and deploying services.  
## Consequences  
* Enables fast and easy automation of CI/CD directly within the GitHub ecosystem.  
* Reduces setup time by leveraging existing workflow templates.  
* Provides visibility and traceability of pipeline runs in pull requests and commits.  
* May require optimization as the project grows in complexity or if advanced pipeline features are needed.
