# Group 1 - Customer Milestone 1 Report

## 1. Executive Summary

### 1.1. Summary of Project and Current Status

Community Garden Planner is an inclusive and accessible mobile and web platform that helps communities to coordinate the care of shared gardens. The project has completed its first milestone with progress across three platforms: web frontend, backend API, and mobile application.

### 1.2. Planned Changes and Next Steps

- Implementing a notification system
- Implementing a reporting system
- Introducing badges to support community interactions

### 1.3. Summary of Customer Feedback and Reflections

Overall, customers expressed satisfaction with the initial version of the project. Their main suggestions for improvement include:

- Introducing a notification system, particularly for urgent garden tasks.
- Enabling users to discuss the timing of tasks within the app.
- Adding a geolocation feature.
- Implementing a “Gardens Near Me” feature to help users discover nearby community gardens.

### 1.4. List and Status of All Project Deliverables

| Deliverable | Description / Link |
|--------------|--------------------|
| **Revised Software Requirements Specification (SRS)** | [SRS](https://github.com/bounswe/bounswe2025group1/wiki/Project-Requirements) |
| **Revised Software Design (UML Diagrams)** | [UML Diagram](https://github.com/bounswe/bounswe2025group1/wiki/Class-Diagram) |
| **Team Development Policies** | Communication plan, Git development policies (e.g., branching, committing): [Communication Plan](https://github.com/bounswe/bounswe2025group1/wiki/Infrastructure-Milestone-Report#32-communication-plan) |
| **Project Plan** | [Project Plan](https://github.com/orgs/bounswe/projects/119) |
| **Weekly Reports and Meeting Notes** | [Meeting Reports](https://github.com/bounswe/bounswe2025group1/wiki#-meeting-reports) |
| **Milestone Review** | [Infrastructure Milestone Report](https://github.com/bounswe/bounswe2025group1/wiki/Infrastructure-Milestone-Report) |
| **Individual Contributions** | [Individual Contributions](https://github.com/bounswe/bounswe2025group1/wiki/Infrastructure-Milestone-Report#6-individual-contributions) |
| **Pre-release Version of Software** | [Release Tag](https://github.com/bounswe/bounswe2025group1/releases/tag/customer-milestone-1_cmpe451-fall2025) |

### 1.5. Evaluation of Deliverables and Impact on Project Plan

All major deliverables for this milestone have been successfully completed and reviewed, meeting the expected functionality and quality standards. The **backend API, web frontend, and mobile application** have reached a stable and functional stage, allowing for integrated testing across all platforms. Documentation deliverables, such as the **SRS, UML diagrams**, and **team policies**, have been revised to reflect the current implementation details and workflow practices.

The documentation deliverables will be reviewed and updated if necessary based on the feedback from customers

### 1.6. Key Decisions and Design Choices

### 1.7. Challenges Encountered

During this milestone, the team faced several challenges, particularly in integrating the backend API with both the web and mobile applications. Differences in data handling and authentication between platforms required additional debugging and coordination.

Another challenge was managing concurrent feature development among multiple team members, which occasionally led to merge conflicts and required refinement of our Git branching strategy. Despite these difficulties, the team resolved the issues through effective communication, documentation, and iterative testing.

## 2. Project Plan

### 2.1. Overview of Current Project Plan

### 2.2. Adjustments Made After Feedback

### 2.3. Upcoming Milestone Goals

## 3. Evaluation of Tools and Processes

### 3.1. Development Process and Workflow

### 3.2. Communication Plan

**Regular Meetings:**

- **Weekly Team Meetings**: Tuesday lab sessions for planning
- **Additional Online Meetings**: Thursday Google Meet sessions
- **Platform-Specific Meetings**: Backend, frontend, and mobile team meetings

**Communication Channels:**

- **GitHub Issues**: Primary task and bug tracking
- **WhatsApp**: Real-time communication and quick questions

### 3.3. Git Policies and Branching Strategy

**Branching Strategy:**

- **Main Branch**: Stable production code, milestone-only merges
- **Dev Branch**: Integration branch for feature development
- **Feature Branches**: `feature/<feature-description>` for new features
- **Bugfix Branches**: `bugfix/<issue-description>` for bug fixes

### 3.4. Issue Tracking and Documentation Practices

### 3.5. Reflections on Team Collaboration and Management

**Strengths:**

- Clearer role distribution compared to CMPE352; responsibilities are better defined.
- Regular communication through weekly Tuesday lab meetings.
- Improved quality focus — less reliance on LLM-generated content.
- Supportive and approachable team environment.

**Areas for Improvement:**

- Cross-platform coordination between web and mobile needs more alignment.
- Progress tracking is limited; it’s hard to see who’s stuck or advancing.
- Team members should internalize the project more and show ownership.

**Suggestions:**

- Schedule short syncs between web and mobile teams to ensure consistent design and logic.
- Use issues, the roadmap and the kanban board effectively.
- Genuinely discuss motivations, how invested we are, and the amount of work we can individually put into shared direction. Expecting the same level of work from everyone is unrealistic, but transparency can make collaboration fairer and smoother.

## 4. Implementation Details

### 4.1. Overview of Implemented Requirements

**Core Features Covered:**

- **User Management**: Registration, authentication, profile management, user following
- **Garden Management**: Garden creation, membership management, role-based access
- **Task Management**: Task creation, assignment, tracking, and status updates
- **Forum System**: Community discussions, post creation, commenting, moderation
- **Weather Integration**: Location-based weather data
- **Accessibility Features**: WCAG 2.1 AA compliance, theme support, keyboard navigation

### 4.2. Frontend Implementation

### 4.3. Backend Implementation

The backend was built using Django Rest Framework (DRF), providing a robust API with a clear Model-View-Serializer architecture. The Django ORM abstracts all interactions with our PostgreSQL database, improving maintainability and security by removing raw SQL.

#### Key Architectural Features

- **Serializers and Migrations:** We used DRF Serializers for secure data validation and conversion between model instances and JSON. Django's built-in Migration system was used to safely manage all database schema changes.

- **Query Performance and Scalability:** To ensure high performance and prevent server overload, the backend was built around key Django principles.
    1. **Lazy QuerySet Evaluation:** Queries are only executed when data is required, allowing us to build complex, filtered queries efficiently.

- **Tooling:** The combination of DRF, PostgreSQL, and the Django ORM proved highly effective, providing rapid development, built-in security, and the relational data integrity required for the application.

### 4.4. Mobile Implementation

### 4.5. Deployment and Containerization

### 4.6. Testing and Quality Assurance

## 5. Requirements Covered in This Milestone

### 5.1. Functional Requirements Addressed

### 5.2. Non-Functional Requirements Addressed

### 5.3. Pending Requirements and Planned Coverage

## 6. Individual Contributions

### Süleyman Tolga Acar

- Responsibilities: I was responsible for full-stack development, focusing on both frontend and backend improvements, bug fixes, code quality maintenance, and documentation. My role included implementing new features, improving user experience, ensuring code quality through linting and formatting, and participating in project planning and milestone activities.

- Main contributions: My contributions to Customer Milestone 1 included implementing critical profile and task management features in both frontend and backend, fixing numerous bugs affecting user experience and functionality, improving error handling across the application, setting up code quality tools (ESLint and Prettier), and contributing to project documentation including the SRS Ethics & Data Protection section and milestone report. I also performed comprehensive testing, generated test data for production, and participated in milestone presentation preparation and delivery.

- Code-related significant issues:
  - Profile Feature Enhancement (#284): Improved profile feature in backend by adding user gardens, followers, following and is following endpoints. PR #285
  - Task Management Features (#286): Added endpoints to fetch user's tasks or gardens, and to update an existing task in backend; implemented drag and drop functionality to update task status in frontend. PR #286
  - Profile Page Bug Fixes (#278): Fixed follow feature and gardens list bugs in profile page. PR #286
  - Task Status Display Fix (#279): Fixed incorrect display and functionality of task status in frontend. PR #286
  - Tasks Page Bug Fix (#280): Fixed the overlapping display of tasks bug in tasks page. PR #286
  - Task Acceptance Feature (#281): Added functionality to accept or decline a task in frontend. PR #286
  - Homepage Tasks Widget Fix (#282): Fixed the incorrect display of tasks widget in homepage. PR #286
  - Error Handling Improvements (#297): Improved frontend error handling by displaying user-friendly messages for failed API requests. PR #300
  - Database Migration Fix (#296): Fixed backend database migration issue. PR #299
  - HTTPS Configuration Fix (#325): Fixed HTTPS configuration bug when running the application in local environment. PR #325
  - Image Count Bug Fix (#322): Fixed image count issue. [commit](https://github.com/bounswe/bounswe2025group1/pull/322/commits/3ae2a56bc05f5e42b776acb87de757bb8e0780ab)
  - Code Quality Setup (#283): Updated frontend dependencies, setup and ran ESLint and Prettier, cleaned up unnecessary config files, implemented a better looking scrollbar. PR #286

- Non-code-related significant issues:
  - Wiki Organization (#209): Moved CMPE 352 wiki pages to archive and organized wiki home page and sidebar to improve documentation accessibility and maintain project history.
  - Contribution Guidelines (#210): Contributed to the creation of contribution guidelines document to establish clear development practices for the team.
  - SRS Documentation: Contributed to the [Ethics and Data Protection section of the Software Requirements Specification document](https://github.com/bounswe/bounswe2025group1/wiki/Project-Requirements#17-ethics--data-protection), ensuring compliance and ethical considerations are properly documented.
  - Milestone Activities: Participated in [milestone 1](https://github.com/bounswe/bounswe2025group1/milestone/1) presentation preparation and delivery, and contributed to the Infrastructure Milestone Report.

- Pull requests that you have created, merged, and reviewed:
  - Created: #278, #279, #280, #281, #282, #283, #285, #286, #297, #299, #300, #325
  - Reviewed and merged: #322 (Image upload for gardens and forum), #323 (Forum visibility for guests), #345 (Orphan branch fix)
  - Conflicts: We encountered a challenging conflict during the orphan branch fix PR #345 due to an unintended push to the dev branch. This required careful analysis of the commit tree and manual resolution to ensure no critical changes were lost.

- Additional information:
  - Performed comprehensive manual testing for the frontend application to ensure quality and user experience
  - Generated and injected test data to the production environment to facilitate testing and demonstration
  - Participated in lab activities including project planning using the GitHub Projects board
  - Actively contributed to team discussions and code reviews to maintain code quality and project standards

## 8. Pre-Release Version Information

### 8.1. Release Details

### 8.2. Deployment and Build Instructions

### 8.3. Links

- [Revised SRS](https://github.com/bounswe/bounswe2025group1/wiki/Project-Requirements)  
- Revised Design (UML)  
- [Project Plan](https://github.com/orgs/bounswe/projects/119/views/6)  
- [Weekly Reports and Meeting Notes](https://github.com/bounswe/bounswe2025group1/wiki#-meeting-reports)  
- Source Code Repository  
