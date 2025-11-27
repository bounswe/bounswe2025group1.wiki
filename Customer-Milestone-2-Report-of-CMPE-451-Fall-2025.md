# Customer Milestone 2 Review

## 1. Summary of Customer Feedback and Reflections

## 2. List and Status of Project Deliverables
| Deliverable | Description / Link | Status |
|--------------|--------------------|-------|
| **Revised Software Requirements Specification (SRS)** | [SRS](https://github.com/bounswe/bounswe2025group1/wiki/Project-Requirements) | Done | 
| **Revised Software Design (UML Diagrams)** | [Software Design](https://github.com/bounswe/bounswe2025group1/wiki#-design) |Done | 
| **Communication Plan** | [Communication Plan](https://github.com/bounswe/bounswe2025group1/wiki#%E2%80%8D-communication-plan) |Done | 
|**Contribution Guidelines**| [Contribution Guidelines](https://github.com/bounswe/bounswe2025group1/wiki/Contribution-Guidelines)|Done | 
| **Project Plan** | [Project Plan](https://github.com/orgs/bounswe/projects/119) |Done | 
| **Weekly Reports and Meeting Notes** | [Meeting Reports](https://github.com/bounswe/bounswe2025group1/wiki#-meeting-reports) |Done | 
| **Milestone Review** | [MVP Milestone Report](https://github.com/bounswe/bounswe2025group1/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025) |Done | 
| **Individual Contributions** | [Individual Contributions](https://github.com/bounswe/bounswe2025group1/wiki/Customer-Milestone-2-Report-of-CMPE-451-Fall-2025#10-individual-contributions) |Done | 
| **Pre-release Version of Software** | [Release Tag](https://github.com/bounswe/bounswe2025group1/releases/tag/customer-milestone-2_cmpe451-fall2025) |Done | 


## 3. Evaluation of the Status of Deliverables and Impact on Project Plan

All planned deliverables—including the revised SRS, updated UML design, communication and contribution guidelines, project plan, weekly reports, milestone review, and individual contribution summaries—have been completed on time. The pre-release version has also been successfully tagged, reflecting the integration of recent features, bug fixes, and improvements across frontend, backend, and mobile platforms.

The completion of these deliverables confirms that development progress is aligned with the project plan. No critical delays were introduced, and the scope of work remains consistent with initial expectations. The finalized documents and stable pre-release build provide a solid foundation for the upcoming final milestone and reduce risks related to planning, coordination, and implementation.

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

**Unit Test Coverage:** 68.82%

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

* By covering a high percentage of statements, unit tests ensure that the building blocks of the application are robust. This minimizes the risk of bugs in individual functions and classes, providing a solid foundation for higher-level features.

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

We have UI/UX tests for the frontend and mobile written [here](https://github.com/bounswe/bounswe2025group1/wiki/UI-UX-Tests) as manual tests.

**Why did you choose these specific test cases?**

* Manual tests were chosen to evaluate aspects that are difficult to automate, such as visual aesthetics, usability, and overall user experience.

**What user scenarios or potential failure points are they validating?**

* Validating the look and feel, responsiveness on different devices, intuitive navigation, and accessibility. Failure points include confusing UI elements, layout shifts, poor color contrast, and janky animations.

**How do your tests collectively ensure the core functionality of your application?**

* They ensure that the application is not only functional but also usable and enjoyable, which is critical for user retention and satisfaction.

## 10. Individual Contributions
### Süleyman Tolga Acar

**Responsibilities:**  
My primary responsibilities included full-stack development with a focus on Frontend and Backend integration. I took ownership of implementing the real-time Chat feature across web, backend, and mobile platforms. I implemented user-facing features such as the Infohub page and Terms & Conditions popup, enhanced the notification system with Firebase deeplinks, and participated in code reviews and debugging critical issues in the Task Board and Authentication flows. I was also responsible for establishing the Frontend testing infrastructure by configuring Vitest and implementing comprehensive unit tests.

**Main contributions:**  
My main contributions centered around three key areas: feature development, infrastructure setup, and quality assurance. I implemented the end-to-end Chat feature using real-time messaging with Firestore database from Firebase and an intuitive chat interface on the frontend. I also implemented the Infohub page with full localization support, added a Terms and Conditions popup to the registration flow, and enhanced user engagement by implementing deeplinks in Firebase notifications. Additionally, I resolved several critical bugs including the Task Board drag-and-drop update issue, the "add task" button visibility bug, and authentication context issues on registration. I significantly improved code quality by configuring Vitest for the frontend and writing comprehensive unit tests for over 10 critical components including `GardenCard`, `GardenModal`, `ImageGallery`, `PostCard`, `PostComposer`, `TaskBoard`, and `TaskWidget`.

**Significant issues:**  

**Code-related:**
1.  **Chat Feature Implementation ([Issue #357](https://github.com/bounswe/bounswe2025group1/issues/357), [PR #356](https://github.com/bounswe/bounswe2025group1/pull/356)):** I designed and implemented a complete real-time chat system using Firestore database from Firebase. On the frontend, I built a responsive chat interface with real-time message updates. I coordinated with the mobile team to ensure the chat feature works seamlessly across platforms.

2.  **Notification Deeplinks ([Issue #419](https://github.com/bounswe/bounswe2025group1/issues/419), [PR #420](https://github.com/bounswe/bounswe2025group1/pull/420)):** I implemented a deeplink system for Firebase notifications that improved user experience significantly. On the backend, I modified notification creation to include deeplink URLs with different patterns for different notification types (e.g., `/garden/{id}` for invitations, `/forum/{id}` for comments). On the frontend, I implemented a notification handler that parses deeplink URLs and navigates users to the appropriate page with correct context loaded, transforming notifications into actionable navigation tools.

3.  **Frontend Testing Infrastructure & Coverage ([Issue #365](https://github.com/bounswe/bounswe2025group1/issues/365), [PR #372](https://github.com/bounswe/bounswe2025group1/pull/372)):** I established a robust testing infrastructure by configuring Vitest with React Testing Library and Istanbul for coverage reporting. I resolved critical i18n integration issues causing test failures and systematically wrote comprehensive unit tests for 10+ components covering rendering, user interactions, loading/error states, and edge cases. I analyzed coverage reports to identify untested code paths and increased the code coverage.

**Non-code-related:**
1.  **Manual Testing & Bug Analysis:** I conducted extensive manual testing of the frontend application, leading to the discovery and documentation of several critical bugs. Most notably, I identified and analyzed the registration auth context issue ([Issue #379](https://github.com/bounswe/bounswe2025group1/issues/379)), where newly registered users weren't being properly logged in. I documented the bug with reproduction steps and proposed solutions.

2.  **UI/UX Tests Creation:** I created comprehensive UI/UX test scenarios ([Issue #446](https://github.com/bounswe/bounswe2025group1/issues/446)) for the frontend to ensure a high-quality user experience. I designed three detailed test scenarios covering critical user journeys: (1) Garden Discovery → Membership → Event Participation → Badge Unlock, (2) User Registration → InfoHub Exploration → Forum Question → Community Response, and (3) Garden Joining → Task Rejection → Infection Alert → Event & Badge Unlock. Each scenario included detailed step-by-step actions, expected results, and pass/fail criteria, enabling systematic manual testing of the entire user experience across web and mobile platforms.

3.  **Firebase Infrastructure Setup:** I set up both development and production Firebase projects ([Issue #401](https://github.com/bounswe/bounswe2025group1/issues/401)), configuring Firestore database rules, and deployment settings for both environments. I also configured Firebase project settings across all three platforms (frontend, backend, and mobile) to use environment-specific credentials. This complete infrastructure setup enabled real-time chat functionality, push notifications, and provided a safer development environment that prevented accidental data pollution in production.

**Pull requests that you have created, merged, or reviewed:**
-   **Created:**
    -   [PR #356](https://github.com/bounswe/bounswe2025group1/pull/356): Implemented chat feature for frontend, mobile and backend.
    -   [PR #353](https://github.com/bounswe/bounswe2025group1/pull/353): Added button to filter posts by followed users and backend support.
    -   [PR #352](https://github.com/bounswe/bounswe2025group1/pull/352): Fixed "add task" button visibility logic.
    -   [PR #351](https://github.com/bounswe/bounswe2025group1/pull/351): Fixed task board update bug and backend visibility logic.
    -   [PR #372](https://github.com/bounswe/bounswe2025group1/pull/372): Configured Vitest and added unit tests for multiple components.
    -   [PR #375](https://github.com/bounswe/bounswe2025group1/pull/375): Fixed chat user cache on logout and register auth context.
    -   [PR #374](https://github.com/bounswe/bounswe2025group1/pull/374): Fixed import issue in chat backend.
    -   [PR #399](https://github.com/bounswe/bounswe2025group1/pull/399): Implemented Frontend infohub page with localization.
    -   [PR #420](https://github.com/bounswe/bounswe2025group1/pull/420): Implemented deeplinks for Firebase notifications.
    -   [PR #402](https://github.com/bounswe/bounswe2025group1/pull/402): Implemented terms and conditions popup.
-   **Reviewed:**
    -   [PR #376](https://github.com/bounswe/bounswe2025group1/pull/376): Reviewed and improved changes for Issue #390 (localization/UI).
    -   [PR #409](https://github.com/bounswe/bounswe2025group1/pull/409): Reviewed Swagger API documentation.
    -   [PR #397](https://github.com/bounswe/bounswe2025group1/pull/397): Reviewed frontend unit test improvements.

**If you experienced any conflicts regarding the pull requests you have engaged in, briefly summarize the conflicts along with how they were resolved.**  
I encountered a minor conflict in the chat backend due to file restructuring in another branch (addressed in [PR #374](https://github.com/bounswe/bounswe2025group1/pull/374)). I resolved this by updating the import paths to match the new structure. Generally, conflicts were resolved by communicating with backend team and merging carefully.

**Additional information:**  
I took the initiative to set up complete Firebase infrastructure for both development and production environments, including Firestore rules and deployment configurations, to prevent data conflicts and ensure a stable testing environment for the team.

### Eymen Celikturk

### Fatih Demir

- **Responsibilities**: My main responsibilities centered on full-stack development across the frontend and backend. I contributed to feature development on both sides of the stack and actively participated in labs. I also helped diagnose and resolve critical issues in the general flows. In addition, I supported the improvement of test coverage by contributing to unit testing and related test implementations.

- **Main Contributions**: I implemented the full notification system, including both push notifications and in-app delivery. I reviewed and provided feedback on key backend pull requests, ensuring consistency and reliability across the codebase. I contributed to test quality by adding unit tests and scenario tests, and I supported the team by helping diagnose and resolve several critical bugs affecting core functionality.


- **Code-related significant issues**:
 
| Issue Name | Issue Link  |
|---------------------------------|-------------------|
|Implement Notifications | [#358](https://github.com/bounswe/bounswe2025group1/issues/358)|
|Notifications for Web Alerts (UI Improvement)|[#390](https://github.com/bounswe/bounswe2025group1/issues/390)|
|Extend Notification Types |[#404](https://github.com/bounswe/bounswe2025group1/issues/404)|


- **Non-code-related significant issues**:

| Issue Name | Issue Link  |
|---------------------------------|-------------------|
|Take Meeting 8 Notes |[#355](https://github.com/bounswe/bounswe2025group1/issues/355)|
|MVP Milestone Report - Parts 2 and 3|[#436](https://github.com/bounswe/bounswe2025group1/issues/436)|


- **Pull requests that you have created, merged, and reviewed**:
  - **Created**:
      
      | PR Name | PR Link  |
      |---------------------------------|-------------------|
  
  - **Reviewed and merged**: 
      | PR Name | PR Link  |
      |---------------------------------|-------------------|
      
  - **Conflicts**: Whenever I encountered a conflict in a PR, I requested changes from the assignee, asking them to merge the develop branch into their branch to resolve the conflicts.

- **Additional information**:
    - Participated in lectures and lab sessions, contributing to project planning and task management through the GitHub Projects board.
    - Actively engaged in team discussions to maintain consistent project planning.
    - Updated and refined some necessary wiki documents in order to ensure documentation alignment with the current development status.
    - I always added tests/unit tests to my PRs.



### Bora Depecik

### Ahmet Ayberk Durak

### Dağhan Erdönmez

### Şimal Güven

### Bahadır Kuşcan

### Basak Tepe

### Ceylanberk Tola
