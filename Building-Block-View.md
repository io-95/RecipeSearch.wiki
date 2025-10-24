# 4. Building Block View

## 4.1 Overview
### Frontend
The frontend is structured into the following building blocks:
- **View:** Vue components responsible for rendering the UI.
- **Client State:** Client-side state management (Pinia) to hold application state.
- **Router:** Manages navigation and maps URLs to specific views.
- **Service:** Provides an abstraction layer for calling the backend REST API.

### Backend
The backend follows a layered architecture inspired by MVC:
- **Router:** Maps incoming HTTP requests to controllers.
- **Controller:** Coordinates requests, validates input, and delegates work to services.
- **Service:** Contains business logic, communicates with models and external APIs.
- **Models:** Define data structures and act as abstraction over the external recipe data.


## 4.2 Relatinships
The following section describes how the internal building blocks of the system interact with each other.
It focuses on the responsibilities and communication between components such as input handling, transaction creation, and data persistence.

Each relationship reflects a logical connection based on usage or data flow, rather than technical implementation details like method calls or class hierarchies.

The goal is to provide a clear understanding of how the major components of RecipeSearch cooperate to fulfill the system's functionality.

- `Recipe`: is a single Recipe entry and is part of `Models`. It contains the attributes `Picture`, `IngridienList`, `Description` and `Youtube_Link`.
- Frotend to Backend: The frontend is communicating over the `Service` module via REST API with the Backend.
- Backend to Frontend: The Backend is communicating over the `Router` module via the same REST API with the frontend and is sending for example a sinlge Recipe in JSON format to the frontend.
- Backend to Database: The backend is communicating over the module `Service` with the Database over an open-source REST API.

## 4.3 Building Block Diagram
<img width="773" height="1269" alt="Buildingblock_view" src="https://github.com/user-attachments/assets/04b0b83e-a38e-4f07-81a0-5c392aca3fff" />

## 4.4 Design Considerations
- The split between frontend and backend enables independent scaling and containerization.
- REST APIs are chosen for simplicity and interoperability.
- The external database is treated as a third-party system: no assumptions are made about its internal structure.

