# 🚀 Project Overview: KindoTest
Welcome to the kindoTest wiki. This project is a full-stack demo application split into four primary pillars: Backend, Frontend, Infrastructure, and Containerization.

## 😵 0. What's it lack (FastAPI)
*  For some reason, i did test with SQLite, but the programme is in postgress there is mismatch on that, that should be a fix. 
*  Error handling, there could be more edges case, but since is just practice purpose, not spend too much time on the deep review.
*  API version, I should really use v1 for example, but didn't bother at that point.
*  It's not production ready to be honest.


## 🛠 1. Backend (FastAPI)
The backend is built with a feature-based structure to ensure scalability and separation of concerns.

Module Architecture
Each feature module contains four distinct layers:

Schema: Database definitions and migrations.

Model: Pydantic objects mapping schemas to API responses.

Service: Business logic (e.g., get_by_id, data processing).

Routes: REST API endpoints.

[!TIP] Uniform Responses: I have standardized the response data structure to make frontend integration predictable and easy.

Data & Testing
Seeder: Since a full Admin UI isn't implemented yet, use the included seeder to load example data.

Testing: Tests run on every push via GitHub Actions.

View Pipeline: [Latest Actions Run](https://www.google.com/search?q=https://github.com/peterhashair/kindoTest/actions)

Disclaimer: Some database logic is simplified for demo purposes; I'm happy to discuss production-grade alternatives during code review.

## 💻 2. Frontend (Vite + React)
A fast, functional UI built with the modern React ecosystem.

Stack: Vite + React + Tailwind CSS.

State Management: Zustand (chosen for its simplicity and low boilerplate).

Testing: Basic E2E coverage is handled by Cypress.

To run tests locally while the container is active:

Bash
npx cypress run
## ☁️ 3. Infrastructure (AWS CDK)
Infrastructure is defined using AWS CDK rather than Terraform, allowing for infrastructure-as-code without the overhead of manual resource naming.

Target: AWS Fargate + ECS.

Note: This layer is currently in a "draft" state as I transitioned from an expired AWS account to Localstack (which has since changed its free-tier policy). It serves as a structural blueprint for deployment.

🐋 4. Docker & Local Dev
The environment is containerized for a "plug-and-play" experience.

Networking: All ports are currently set to public for testing/debugging purposes.

Quick Start:

Bash
docker-compose up --build
## 📝 Additional Notes
This project is intended as a technical code sample. While it demonstrates a full end-to-end flow, there are several areas (styling, specific DB constraints, pipeline automation) where I have prioritized "demo-ready" functionality over production hardening.

Questions? Feel free to open an issue or reach out!