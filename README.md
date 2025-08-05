Full Stack Angular + ASP.NET Core Project
This project demonstrates a modern full-stack web application using Angular (frontend) and ASP.NET Core Web API (backend), aligned with clean architecture practices and Dockerized for simplified deployment. It’s structured for maintainability, scalability, and enterprise-grade development workflows.

This project is inspired by concepts from Pluralsight: Integrating Angular with ASP.NET Core RESTful Services, and customized to reflect real-world scenarios I’ve worked on professionally.

🎯 Project Goals
Separation of Concerns: Keep Angular and ASP.NET Core codebases isolated for easier upgrades and CI/CD pipelines.

Scalable Architecture: Follows modular and layered architecture, supporting independent development of frontend and backend services.

Docker-Ready: Includes Dockerfiles for frontend and backend to streamline containerization and deployment.

MVC Compatibility: Supports traditional MVC controllers/views alongside Angular for hybrid application needs.

Cross-Origin Ready: CORS is enabled and configurable to support development and production scenarios.

Running Locally (Integrated Mode)
bash
Copy
Edit
# Frontend
cd Client
npm install
ng build --watch
bash
Copy
Edit
# Backend
dotnet restore
dotnet build
dotnet watch run