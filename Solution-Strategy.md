# 3. Solution Strategy

## 3.1 Basic Architecture
The RecipeSearch project follows a lightweight client-server architecture. 
This approach provides a clear separation of concerns between frontend and 
backend and is sufficient for the scope of this project.

## 3.2 Technology Stack
- **Frontend**: The frontend is implemented with `Vue.js`. This framework is well-suited 
  for building small to medium-sized web applications thanks to its component-based 
  architecture and approachable ecosystem.
- **Backend**: The backend is built with `Node.js/Express`. This choice offers a fast 
  development setup, a large ecosystem of libraries, and efficient handling of 
  asynchronous API calls.
- **External Data Source**: Recipe data is retrieved via the open REST API provided 
  by *TheMealDB*.
- **Communication**: Frontend and backend communicate via a REST API, chosen for 
  its simplicity, statelessness, and broad adoption.

## 3.3 Quality Goals
To achieve scalability and portability, both frontend and backend are deployed in 
Docker containers. This setup also enables a faster and standardized CI/CD process. 
Furthermore, the architecture emphasizes maintainability and extensibility through 
a clear separation of responsibilities.