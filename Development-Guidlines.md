# Development Guidelines for BudgetBook

These guidelines define the conventions and workflow for developing and maintaining the RecipeSearch project. They aim to ensure consistent code quality, traceable changes, and clear documentation throughout the project lifecycle.

## 1. Coding Conventions
comming soon.

## 2. Documentation Standards

The software architecture and documentation follow the **[arc42](https://arc42.org)** template. All major architectural decisions, component structures, and runtime behaviors must be documented accordingly.

The documentation is maintained in the project’s GitHub Wiki and includes:
- Architectural overviews (context, building blocks, runtime, etc.)
- UML diagrams (class, sequence, use case)
- Development and usage notes

Diagrams are maintained using [draw.io](https://draw.io) or PlantUML.

## 3. Version Control Strategy

This project uses **Git** for version control and is hosted on GitHub.

The following branching strategy applies:

- `main`:  
  - Always contains the latest **stable, deployable version** of the application.  
  - Changes are merged into `main` only via pull requests from tested feature branches.
  
- `dev`:  
  - Integration branch for **active development**.  
  - Features, bugfixes, and experiments are merged into `dev` before going to `main`.

- `feature/<name>` and `bugfix/<name>`:  
  - Each new feature or bugfix must be implemented in its own branch following the naming pattern.  
  - Branches should be based on `dev`.

### Example branch names:
- `feature/add_landingpage`
- `bugfix/fix_button_color_change_on_click`

## 4. Commit Guidelines

To ensure clear project history:

- Write descriptive commit messages in English.
- Use the present tense ("Add", "Fix", "Refactor")  
- Group related changes in a single commit (do not mix unrelated edits).

## 5. Tooling and Environment
comming soon.
