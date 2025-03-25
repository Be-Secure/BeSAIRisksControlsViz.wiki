# Development Guidelines

## 1. Coding Standards

* **JavaScript:** (Specify: Style guide, e.g., Airbnb, Google)
* **HTML/CSS:** (Specify: Conventions, e.g., BEM)
* **Naming Conventions:** Clear and descriptive names.
* **Comments:** Use clear and concise comments.

## 2. Project Structure

* (Specify: File and folder organization)
* (Specify: Component-based architecture if using React)

## 3. Version Control

* **Git Workflow:** (Specify: Gitflow, etc.)
* **Branching:** Use feature branches.
* **Commit Messages:** Follow a consistent format.

## 4. Test-Driven Development (TDD)

* **TDD Workflow:**
    1.  Write a test for a specific functionality.
    2.  Run the test to confirm it fails (as expected).
    3.  Write the minimum code to pass the test.
    4.  Run the test again (it should pass).
    5.  Refactor the code.
    6.  Repeat.
* **Testing Conventions:**
    * Tests are located in a dedicated `tests` folder or similar.
    * Use descriptive test names.
    * Write clear and concise test assertions.
    * Aim for high code coverage.
    * Use code assistance tools (e.g., GitHub Copilot) to generate test stubs and suggestions.
* **Testing Approach:**
    * We use automated testing to ensure the quality and reliability of the code. Refer to the project's documentation for details on the specific testing framework and setup.
* **Test Coverage:**
    * We aim for high test coverage. We use coverage reports to identify areas of code that lack sufficient testing.
* **Integration Tests:**
    * For testing the chord chart rendering and other complex interactions, we use integration tests that verify the system behaves correctly with different datasets and states.
* **UI Component Testing (If Applicable):**
    * If the project involves a UI framework, we use appropriate tools to test UI components, ensuring they render correctly and respond to user interactions.

## 5. Code Reviews

* Use pull requests for code reviews.
* Provide constructive feedback.

## 6. Dependency Management

* Use npm/yarn for dependency management.
* Keep dependencies updated.

## 7. Accessibility

* Follow WCAG guidelines.

## 8. Performance

* Optimize code for performance.

## 9. Documentation

* Update Wiki and in code comments.

## 10. Overall Workflow

<img width="240" alt="image" src="https://github.com/user-attachments/assets/f81de31e-f31b-4105-86f0-9044fe3108d1" />