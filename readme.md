# Fitness Tracker

A full-stack, containerized web application designed to track strength training and cardio sessions. Built with a React
frontend and a FastAPI backend, this project uses a strictly typed, fully normalized PostgreSQL database to handle
complex workout relationships and user authentication.

**Author:** Andrew Velasquez

## The Process
This project was built to solve the need for a customizable, terminal-aesthetic workout logger. The development process was
broken down into several phases:
1. **System Design:** Architecting a relational database capable of handling diverse workout types (e.g., upper body strength
vs. distance running) without cluttering a single table with null values.
2. **Backend Construction:** Building a robust FastAPI server utilizing SQLAlchemy for ORM interactions and Pydantic for 
strict request/response validation.
3. **Security:** Implementing secure user registration and JWT-based authentication so users only have access to their specific
data.
4. **Frontend Integration:** Developing a responsive React dashboard that dynamically adjusts its form fields based on the
selected workout focus (cardio vs. strength) and securely communicates with the protected API endpoints.
5. **Containerization:** Wrapping the entire stack (Frontend, Backend, Database) in Docker to ensure a consistent, reproducible
development environment.

## What I Learned
Building this application provided deep, hands-on experience with production-level full-stack debugging and architecture:
* **Database Normalization:** Transitioning from a flat data structure to a normalized relational model 
(`WorkoutSession` -> `ExerciseLog`) using foreign keys and UUIDs to properly associate users, workouts, and specific
exercises.
* **Strict Data Validation:** Mastering Pydantic schemas to ensure the frontend and backend spean the exact same language, including
catching tricky "inheritance traps" where subclasses accidentally inheirt unwanted required fields.
* **Network & Security:** Diagnosing the difference between true CORS errors and masked `500 Internal Server Errors`, and
properly handling `https` vs `http` local development snags.
* **Docker Cache Management:** Learning how Docker's invisible caching mechanisms work and hot to forcefully clear "ghost caches"
(`--no-cache`) to ensure containerized environments are running the latest compiled code.
* **Database Constraint:** Utilizing PostgreSQL `CheckConstraints` to ensure data integrity at the database level
(e.g., preventing a strength log from saving without a defined weight).

## Overall Growth
This project marked a significant step forward from basic scripting to professional software enginerring. I moved beyond
simple CRUD apps and successfully integrated enterprise-grade concepts:
* Managing complex application state in React.
* Enforcing strict backend validation protocols.
* Orchestrating multi-container environments with Docker Compose.
* Writing clean, secure routing logic that protects user data.

## How Can It Be Improved
While the core pipeline is highly functional, future iterations of this project will focus on enhanced data visualization
and usability:
* **Analytics Dashboard:** Integrating a charting library (like Recharts or Chart.js) to visualize volume over time, 1RM
progression, and weekly mileage.
* **Edit Functionality:** Adding the ability to modify existing workout logs without needing to delete and recreate the entire session.
* **Exercise Dictionary:** Expanding the database to include a master table of exercises with associated muscle groups to
allow for deeper filtering and analytics.
* **Pagination:** Implementing lazy loading or pagination on the history feed to optimize performance as the user's workout
database grows.

## Running The Project
This project is fully containerized. To run it locally, ensure you have Docker Desktop installed.

1. Clone the repository.
2. Navigate to the project root directory.
3. Run the following command to build and launce the containers:
    ```bash
    docker compose up --build
    ```

## Video Demonstration
[[Demo.mov]]
