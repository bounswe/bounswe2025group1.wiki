# Milestone Review

## 1. Summary of Customer Feedback and Reflections

## 2. List and Status of Project Deliverables

## 3. Evaluation of the Status of Deliverables and Impact on Project Plan

## 4. Evaluation of Tools and Processes

## 5. Requirements Addressed in this Milestone

## 6. Planning and Team Process

### Changes and Improvements

### Project Completion Plan

### Detailed Project Plan

## 7. Utilized Standards

### Standard 1: [Standard Name]
*   **Artifact Link:** [Link]
*   **Reasoning:** [Explanation]

## 8. UX Design

### 8.1 Key Use Case

### 8.2 Analysis: Connecting Use Case to Principles

*   **Accessibility:**

*   **Inclusivity:**

*   **Ethical Considerations:**

## 9. Testing

### 9.1 Unit Tests

#### 9.1.1 Frontend Unit Tests

We have unit tests for each component and page in the frontend named `<component_name>.test.jsx` located next to the component. We use `vitest` with `react-testing-library` for testing and [`istanbul`](https://istanbul.js.org/) for coverage report.

**Unit Test Coverage:** 93.58%

#### 9.1.2 Backend Unit Tests

We have unit tests for each view/serializer in the backend. We use `django` for testing and `coverage` for coverage report.

**Unit Test Coverage:** 95%

#### 9.1.3 Mobile Unit Tests

We have unit tests for components and pages in the mobile app named `<component_name>.test.js` located in the `__tests__` directory under the same parent directory of the component. We use `jest` for testing and `jest --coverage` for coverage report.

**Unit Test Coverage:** 93.58%

**Why did you choose these specific test cases?**

* We chose to test individual components (Frontend/Mobile) and models/serializers (Backend) in isolation to ensure that the smallest units of code function correctly before being integrated. This allows for quick feedback and easier debugging.

**What user scenarios or potential failure points are they validating?**

* **Frontend/Mobile:** Validating that components render correctly with different props (e.g., `GardenBadges` earned vs unearned), handle user interactions (e.g., clicking buttons in `ForumList`), and display correct states (loading, error, success). Failure points include broken UI rendering, incorrect state updates, and unhandled exceptions.
* **Backend:** Validating data integrity (Models), correct data transformation (Serializers), and business logic (e.g., `profile.follow`, `ReportingSystem`). Failure points include invalid data being saved, incorrect calculations, and logic errors in methods.

**How do your tests collectively ensure the core functionality of your application?**

* By covering a high percentage of statements (93-95%), unit tests ensure that the building blocks of the application are robust. This minimizes the risk of bugs in individual functions and classes, providing a solid foundation for higher-level features.

### 9.2 Integration Tests

We have integration tests for the API of major features like gardens, tasks and users in the backend located in the `tests.py` file in the `APITests` class. We use `rest_framework.test` for testing.

**Why did you choose these specific test cases?**

* We chose to test API endpoints to verify that different parts of the backend (views, serializers, models, database) work together correctly. These tests simulate real HTTP requests, which is closer to how the frontend interacts with the backend.

**What user scenarios or potential failure points are they validating?**

* Validating complete user flows such as registering, logging in, creating gardens, joining gardens, posting in forums, and reporting content. Failure points include broken API endpoints, database constraint violations, permission errors (e.g., non-admin accessing admin reports), and incorrect HTTP response codes.

**How do your tests collectively ensure the core functionality of your application?**

* They ensure that the backend API, which serves as the core logic for both web and mobile apps, is reliable and correctly handles data flow and business rules across multiple layers.

### 9.3 End-to-end (E2E) Tests

We have end-to-end tests for the frontend. We use `selenium` for testing.

**Why did you choose these specific test cases?**

* We used Selenium to simulate real user interactions within the browser. This ensures that the integrated system (Frontend + Backend) works as expected from the user's perspective, catching issues that might be missed by isolated unit or integration tests.

**What user scenarios or potential failure points are they validating?**

* Validating critical user journeys like "Sign up -> Create Garden -> Add Task" or "Login -> Browse Forum -> Comment". Failure points include navigation issues, broken cross-component interactions, and network integration issues between frontend and backend.

**How do your tests collectively ensure the core functionality of your application?**

* They provide the final seal of approval by verifying that the application works as a cohesive whole in a production-like environment, ensuring the most critical features are usable by end-users.

### 9.4 UI/UX Tests

We have UI/UX tests for the frontend and mobile written [here]() as manual tests.

**Why did you choose these specific test cases?**

* Manual tests were chosen to evaluate aspects that are difficult to automate, such as visual aesthetics, usability, and overall user experience.

**What user scenarios or potential failure points are they validating?**

* Validating the look and feel, responsiveness on different devices, intuitive navigation, and accessibility. Failure points include confusing UI elements, layout shifts, poor color contrast, and "janky" animations.

**How do your tests collectively ensure the core functionality of your application?**

* They ensure that the application is not only functional but also usable and enjoyable, which is critical for user retention and satisfaction.

## 10. Individual Contributions