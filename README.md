Full Stack Angular + ASP.NET Core Project
This project showcases a modern, full-stack web application built using Angular (frontend) and ASP.NET Core Web API (backend), adhering to clean architecture practices and utilizing Docker for simplified deployment. It’s structured for maintainability, scalability, and enterprise-grade development workflows.

This project is inspired by concepts from Pluralsight: Integrating Angular with ASP.NET Core RESTful Services, and customized to reflect real-world scenarios I’ve worked on professionally.

🎯 Project Goals
Separation of Concerns: Keep Angular and ASP.NET Core codebases isolated for easier upgrades and CI/CD pipelines.

Scalable Architecture: Follows modular and layered architecture, supporting independent development of frontend and backend services.

Docker-Ready: Includes Dockerfiles for frontend and backend to streamline containerization and deployment.

MVC Compatibility: Supports traditional MVC controllers/views alongside Angular for hybrid application needs.

Cross-Origin Ready: CORS is enabled and configurable to support development and production scenarios.

🧰 Tech Stack
Frontend: Angular 16+ (TypeScript, RxJS, Angular CLI)

Backend: ASP.NET Core 5+ Web API

Build Tools: Node.js, .NET CLI

Containerization: Docker (Dockerfile & docker-compose)

Architecture: Clean Architecture (Domain, Application, Infrastructure, API)

🚀 Getting Started
Node.js 14+

.NET 5+ SDK

Angular CLI
Install globally with:
npm install -g @angular/cli

Running Locally (Integrated Mode)

# Frontend
cd Client
npm install
ng build --watch

# Backend
dotnet restore
dotnet build
dotnet watch run
Visit: http://localhost:5000

🐳 Docker Setup
To run the project with Docker:
Docker-compose up --build

This will start both:

Angular App (on port 4200)

ASP.NET Core API (on port 5000)

🔐 Security Notes
CORS is configured in Startup. You may wish to fine-tune it for production.

XSRF Protection is enabled by default for unsafe HTTP methods. If you plan to use JWT-based auth, adjust accordingly.

📁 Folder Structure

├── Client/                 # Angular frontend
├── API/                    # ASP.NET Core Web API
├── Dockerfile              # Docker config for API
├── docker-compose.yml      # Docker orchestration

About Me
I’m a Software Engineer experienced in developing full-stack enterprise applications using Angular, ASP.NET Core, Entity Framework, and Docker. I build scalable, clean-architecture-based solutions that integrate seamlessly with CI/CD workflows.
