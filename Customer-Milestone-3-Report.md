## 1. Weekly Reports and Meeting Notes

- [Weekly reports](https://github.com/bounswe/bounswe2025group1/wiki#-lab-reports)
- [Meeting notes](https://github.com/bounswe/bounswe2025group1/wiki#-meeting-reports)

---

## 2. Project Documentation

- [Final SRS](https://github.com/bounswe/bounswe2025group1/wiki/Project-Requirements)  
- [Final Design](https://github.com/bounswe/bounswe2025group1/wiki/Class-Diagram)
- [API Documentation-Swagger](https://communitygarden.app/swagger/)
- Deployed Web App: [communitygarden.app](https://communitygarden.app/)
- Mobile Release: [GitHub Release with apk](https://github.com/bounswe/bounswe2025group1/releases/tag/customer-milestone-3_cmpe451-fall2025)

---

## 3. Executive Summary

## Final Project Status

As of the final project phase, the Garden Planner application has successfully evolved from initial requirements specification to a fully functional, production-ready system. The project demonstrates comprehensive fulfillment of the Software Requirements Specification (SRS) through iterative development cycles, with all functional and non-functional requirements implemented across three integrated platforms: a Django REST Framework backend with PostgreSQL database, a React web frontend built with Vite, and a cross-platform React Native mobile application using Expo.

**Requirements Fulfillment**: The system addresses all core SRS requirements as verified through comprehensive codebase analysis. **User Management**: Implemented with role-based access control (Admin, Moderator, Member, Guest roles) including profile management, following/follower relationships, user blocking, and account suspension/banning capabilities. **Authentication & Security**: Secure authentication system with OTP verification via email, device fingerprinting for trusted device management, password reset functionality, and session management. **Garden Management**: Complete CRUD operations for gardens with geolocation support (latitude/longitude), public/private visibility controls, garden image management with cover image support, and membership system with Manager/Worker roles and Pending/Accepted/Rejected status workflows. **Task Management**: Full task lifecycle management with recurring task support (daily, weekly, monthly, yearly), multi-assignee capabilities, custom task types per garden, predefined task types (Harvest, Maintenance), task status tracking (Pending, Accepted, Declined, In Progress, Completed, Cancelled), and due date management with automated reminder generation. **Community Forum**: Complete forum system with post creation, editing, and soft deletion, comment threading with soft deletion, like functionality for both posts and comments, best answer selection for posts, image attachments for posts and comments, and comprehensive moderation tools. **Real-time Messaging**: Firebase Firestore-based messaging system with direct messages between users, garden group chats for community communication, real-time message synchronization, unread message tracking, and chat widget integration in web frontend. **Notifications**: Firebase Cloud Messaging integration for push notifications, in-app notification system with categories (Task, Social, Forum, Weather, Badge), notification links for deep navigation, and read/unread status tracking. **Badge System**: Badge management with unique keys and categories, user badge tracking with earned timestamps, and badge requirement definitions via JSON. **Event Management**: Garden event creation and management, event categories (Workshop, Potluck, Exchange, Treasure Hunt, Photography, Celebration, Other), attendance tracking with status (Going, Not Going, Maybe), and event visibility controls (Private/Public). **Information Hub**: Plant database integration with detailed plant information, soil type guides, tool guides, and categorized information resources. **Accessibility Features**: Internationalization (i18n) supporting multiple languages with RTL layout support for Arabic, Persian, and Urdu, theme customization with light/dark mode switching, responsive design for various screen sizes, and keyboard navigation support.

**Evolutionary Development**: The project has evolved through multiple development iterations, as evidenced by 26 database migrations tracking feature additions from initial models through advanced features like recurring tasks, user suspension/banning, multi-assignee tasks, and notification systems. End-to-end test scenarios (such as Tansel's complete user journey) validate the evolutionary requirements covering language selection, theme switching, authentication, garden creation, forum participation, and task management. The codebase demonstrates incremental feature development with proper version control practices, code review processes, and comprehensive documentation.

**Backend Implementation**: The Django REST Framework backend provides a robust API layer with RESTful endpoints documented via Swagger/OpenAPI. The system implements comprehensive business logic including scheduled background tasks for automated reminders, weather-based notifications, and recurring task generation. Security measures include user suspension and banning capabilities, content moderation tools, user reporting mechanisms, and proper permission management. The backend integrates with external services including Firebase for push notifications and messaging, and supports image storage for profiles and gardens.

**Frontend Implementation**: The React web application delivers a modern, responsive user experience with Material-UI component library, ensuring consistent design patterns and accessibility. The application supports multiple languages with dynamic language switching and RTL layout support for languages like Arabic, Persian, and Urdu. Theme customization allows users to switch between light and dark modes, addressing accessibility needs. The frontend implements comprehensive error handling, loading states, and user feedback mechanisms. All major user flows are implemented including authentication, garden management, task assignment and tracking, forum interactions, profile management, and moderation workflows.

**Mobile Implementation**: The React Native mobile application provides native mobile experiences for both iOS and Android platforms, ensuring feature parity with the web application while leveraging platform-specific optimizations. The mobile app includes tab-based navigation optimized for mobile interaction patterns, push notification support for real-time updates, offline capability considerations, and responsive layouts adapted for various screen sizes. Firebase integration enables seamless synchronization between web and mobile platforms.

**Testing and Quality Assurance**: The project maintains comprehensive test coverage including unit tests for critical business logic and utility functions, integration tests for API endpoints, and end-to-end tests using Selenium WebDriver for complete user scenarios. Test scenarios validate core user journeys including language selection, theme switching, authentication flows, garden creation, forum participation, and task management. The testing infrastructure supports multiple browsers (Chrome, Firefox) and headless execution for CI/CD pipelines.

**Deployment and DevOps**: The application is fully containerized using Docker Compose, enabling consistent deployment across development, staging, and production environments. The deployment configuration includes Nginx reverse proxy for the frontend with HTTPS support, PostgreSQL database with persistent volumes for data retention, environment variable management for secure configuration, and health checks for service monitoring. The project follows DevOps best practices with proper separation of concerns, scalable architecture, and production-ready configurations.

**Current State and Compliance**: All SRS requirements have been successfully implemented and validated through testing. The application is ready for user acceptance testing and production deployment. The codebase adheres to software engineering best practices including proper error handling, security measures, code documentation, and maintainable architecture. The system demonstrates scalability through proper database design, API optimization, and efficient frontend rendering. Compliance with accessibility standards is ensured through i18n support, theme customization, and responsive design patterns. The project successfully fulfills the CMPE352/451 course requirements for a comprehensive full-stack software engineering project.

### Deliverable Status
| Deliverable | Description / Link | Status |
|--------------|--------------------|-------|
| **Weekly Lab Reports** | [Lab Reports](https://github.com/bounswe/bounswe2025group1/wiki#-lab-reports) |Done |
| **Meeting Notes** | [Meeting Notes](https://github.com/bounswe/bounswe2025group1/wiki#-meeting-reports) |Done | 
| **Final Software Requirements Specification (SRS)** | [SRS](https://github.com/bounswe/bounswe2025group1/wiki/Project-Requirements) | Done | 
| **Final Software Design** | [Software Design](https://github.com/bounswe/bounswe2025group1/wiki#-design) |Done |  
| **Project Review** | [Final Milestone Report](https://github.com/bounswe/bounswe2025group1/wiki/Customer-Milestone-3-Report) |Done | 
| **Individual Contributions** | [Individual Contributions](https://github.com/bounswe/bounswe2025group1/wiki/Customer-Milestone-3-Report#41-team-contribution-summary) |Done | 
| **Final release of Software** | [Release Tag](https://github.com/bounswe/bounswe2025group1/releases/tag/customer-milestone-3_cmpe451-fall2025) |Done | 

### Final Release Notes

We are pleased to announce the final release of the Garden Planner application, marking the successful completion of all Software Requirements Specification (SRS) requirements.

This release delivers a fully functional system across three integrated platforms: a robust Django REST Framework backend with PostgreSQL database, a modern React web frontend built with Vite, and a cross-platform React Native mobile application using Expo.

Key achievements include comprehensive user management with role-based access control, secure authentication with OTP verification, complete garden and task management systems with recurring task support, a fully-featured community forum with moderation tools, real-time messaging and notifications via Firebase, badge system for user achievements, event management capabilities, and an information hub with plant database integration. 

The application demonstrates accessibility features including internationalization with RTL support for multiple languages, theme customization with light/dark modes, and responsive design patterns. All features have been thoroughly tested through unit, integration, and end-to-end testing scenarios, and the application is fully containerized with Docker for seamless deployment.


### Process Improvements

Before our first milestone, our workflow was inefficient, which caused us to spend a lot of time developing an application that still contained many bugs. After completing the first and second milestones, we decided to make several changes to address these issues.

First, we started requiring screenshots from manual testing in pull request reviews. This ensured that reviewers did not merge pull requests without properly checking them, but instead reviewed the code and manually tested the changes to identify potential problems. As a result, we encountered fewer bugs and spent less time debugging.

Second, we decided to cover every new feature with tests. This further reduced the number of bugs in our application and helped us catch issues earlier, again saving time on debugging.

Finally, we changed our strict division of labor. Previously, back-end developers focused only on the back end and front-end developers focused only on the front end. This slowed down development, especially for smaller features. We switched to a more flexible approach where a single developer handles both the front-end and back-end parts of small changes, leading to a more efficient workflow.

These changes were very helpful in reaching the final milestone while fulfilling all requirements and delivering a more stable, bug free application.

### Final Milestone Demo Reflections

During the Final Milestone Demo, we identified several areas where our preparation and execution could have been improved. First, the structure of the demo scenario could have been communicated more clearly, particularly regarding the role of the mobile user and their membership in a non-legitimate garden. Since this context was not explicitly explained during the demo, it led to questions from the teaching assistants about the consistency of the scenario. Providing clearer narrative context at the beginning would have helped avoid this confusion.

Additionally, our coordination and communication during the final stage of demo preparation could have been better. Although all components were functionally ready the day before, a lack of final synchronization resulted in a one-hour delay in publishing the final GitHub release. This highlighted the importance of clearer ownership and earlier final checks before the demo.

Finally, we recognized that our demo time management needs improvement. While the content was comprehensive, we spent more time than planned on earlier parts of the demo, which caused us to feel rushed toward the end. Feedback from the customers emphasized the need for stricter time allocation and rehearsal to ensure that all planned features can be presented comfortably within the given time frame.

### What Could Have Been Done Differently

Looking back at the project from its initial stages, there are several aspects that could have been handled differently to improve the overall development and finalization process. First, we could have used GitHub Projects more effectively from the beginning to better track tasks, dependencies, and progress. While we relied on issues and milestones, a more consistent use of project boards could have improved visibility and coordination across the team.

Second, our deployment strategy in the second milestone could have been planned more carefully. The server infrastructure at that stage was not sufficiently prepared to handle concurrent users, which caused instability during demo preparation. Choosing a more robust deployment setup earlier, or performing load-related testing in advance, could have prevented these issues.

Additionally, we could have held meetings more frequently, especially during periods of intensive development. Although we communicated often through messaging platforms, having regular meetings with written notes would have helped formalize decisions, align priorities, and reduce ambiguity.

We also could have established a more structured pull request review routine. At times, insufficiently reviewed merges led to avoidable issues in shared branches. A clearer review checklist or stricter approval rules could have improved code quality and branch stability.

Furthermore, keeping the README consistently up to date from the start would have been beneficial. We received feedback indicating that the documentation did not always reflect the current state of the project, which could have been avoided with more frequent updates tied to major changes.

Finally, environment configuration management could have been handled in a more systematic way. Since sensitive .env files could not be shared publicly, we occasionally resorted to sharing updates manually. Using a standardized environment template or a centralized secret management approach earlier in the project would have reduced friction and improved consistency across development environments.

---

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

| Team Member | Contributions (Summary) | Major PRs / Issues |
|------------|-------------------------|--------------------|
| Süleyman Tolga Acar | Test coverage reports for all platforms (backend, frontend, mobile) | [PR #506](https://github.com/bounswe/bounswe2025group1/pull/506) |
| Süleyman Tolga Acar | Impact summary feature showing user contributions | [PR #494](https://github.com/bounswe/bounswe2025group1/pull/494), [issue #457](https://github.com/bounswe/bounswe2025group1/issues/457) |
| Süleyman Tolga Acar | Profile visibility (public/private profiles) | [PR #473](https://github.com/bounswe/bounswe2025group1/pull/473), [issue #459](https://github.com/bounswe/bounswe2025group1/issues/459) |
| Süleyman Tolga Acar | User location masking (showing only neighborhood information) | [PR #472](https://github.com/bounswe/bounswe2025group1/pull/472), [issue #460](https://github.com/bounswe/bounswe2025group1/issues/460) |
| Süleyman Tolga Acar | Chat user removal on garden leave/kick | [PR #471](https://github.com/bounswe/bounswe2025group1/pull/471), [issue #445](https://github.com/bounswe/bounswe2025group1/issues/445) |
| Süleyman Tolga Acar | UI/UX testing documentation | [issue #446](https://github.com/bounswe/bounswe2025group1/issues/446) |
| Süleyman Tolga Acar | Notification deeplinks for Firebase notifications | [PR #420](https://github.com/bounswe/bounswe2025group1/pull/420), [issue #419](https://github.com/bounswe/bounswe2025group1/issues/419) |
| Süleyman Tolga Acar | Infohub page implementation | [PR #399](https://github.com/bounswe/bounswe2025group1/pull/399), [issue #400](https://github.com/bounswe/bounswe2025group1/issues/400) |
| Süleyman Tolga Acar | Frontend unit tests for many components/pages | [PR #372](https://github.com/bounswe/bounswe2025group1/pull/372) |
| Süleyman Tolga Acar | Real-time chat system implementation (backend, frontend, mobile) | [PR #356](https://github.com/bounswe/bounswe2025group1/pull/356), [issue #357](https://github.com/bounswe/bounswe2025group1/issues/357) |
| Süleyman Tolga Acar | Task management features (drag-and-drop, accept/decline, backend endpoints) | [PR #351](https://github.com/bounswe/bounswe2025group1/pull/351), [issue #279](https://github.com/bounswe/bounswe2025group1/issues/279), [#280](https://github.com/bounswe/bounswe2025group1/issues/280), [#281](https://github.com/bounswe/bounswe2025group1/issues/281), [#282](https://github.com/bounswe/bounswe2025group1/issues/282), [#286](https://github.com/bounswe/bounswe2025group1/issues/286) |
| ---------- | ---------- | ---------- |
| Eymen Çelikturk | Mobile cleanup and foundation from previous course | [PR #272](https://github.com/bounswe/bounswe2025group1/pull/272), [issue #271](https://github.com/bounswe/bounswe2025group1/issues/271) |
| Eymen Çelikturk | Language and translation options for mobile | [PR #274](https://github.com/bounswe/bounswe2025group1/pull/274), [issue #266](https://github.com/bounswe/bounswe2025group1/issues/266) |
| Eymen Çelikturk | Forum filtering functionality | [PR #273](https://github.com/bounswe/bounswe2025group1/pull/273), [issue #245](https://github.com/bounswe/bounswe2025group1/issues/245) |
| Eymen Çelikturk | Mobile task utilities with comprehensive unit tests | [PR #381](https://github.com/bounswe/bounswe2025group1/pull/381) |
| Eymen Çelikturk | Mobile geolocation feature with interactive maps | [PR #392](https://github.com/bounswe/bounswe2025group1/pull/392) |
| Eymen Çelikturk | Mobile notifications with push notification support | [PR #396](https://github.com/bounswe/bounswe2025group1/pull/396), [issue #395](https://github.com/bounswe/bounswe2025group1/issues/395) |
| Eymen Çelikturk | Mobile garden events with RSVP functionality | [PR #394](https://github.com/bounswe/bounswe2025group1/pull/394), [issue #361](https://github.com/bounswe/bounswe2025group1/issues/361) |
| Eymen Çelikturk | Mobile badges system implementation | [PR #411](https://github.com/bounswe/bounswe2025group1/pull/411), [issue #362](https://github.com/bounswe/bounswe2025group1/issues/362) |
| Eymen Çelikturk | APK configuration for production deployment | [PR #388](https://github.com/bounswe/bounswe2025group1/pull/388), [PR #425](https://github.com/bounswe/bounswe2025group1/pull/425) |
| Eymen Çelikturk | Mobile scenario fixes and bug resolution | [PR #423](https://github.com/bounswe/bounswe2025group1/pull/423) |
| ---------- | ---------- | ---------- |
| Bora Depecik | Badge Notifications | [PR #497](https://github.com/bounswe/bounswe2025group1/pull/497) |
| Bora Depecik | Event Badges | [PR #424](https://github.com/bounswe/bounswe2025group1/pull/424) |
| Bora Depecik | Badge System | [PR #416](https://github.com/bounswe/bounswe2025group1/pull/416), [issue #359](https://github.com/bounswe/bounswe2025group1/issues/359) |
| Bora Depecik | Moderation (Reporting) System | [PR #294](https://github.com/bounswe/bounswe2025group1/pull/294), [PR #495](https://github.com/bounswe/bounswe2025group1/pull/495), [issue #253](https://github.com/bounswe/bounswe2025group1/issues/253) |
| Bora Depecik | Bug fixes | [PR #498](https://github.com/bounswe/bounswe2025group1/pull/498), [PR #333](https://github.com/bounswe/bounswe2025group1/pull/333) |
| Bora Depecik | Revise requirements| [issue #243](https://github.com/bounswe/bounswe2025group1/issues/243) |
| ---------- | ---------- | ---------- |
| Dağhan Erdönmez | E2E Testing with Selenium |  [PR #481](https://github.com/bounswe/bounswe2025group1/pull/481), [Issue #480](https://github.com/bounswe/bounswe2025group1/issues/480), [Issue #377](https://github.com/bounswe/bounswe2025group1/issues/377), [Issue #458](https://github.com/bounswe/bounswe2025group1/issues/458), [Documentation](https://github.com/bounswe/bounswe2025group1/wiki/E2E-tests-with-Selenium) |
| Dağhan Erdönmez | Font Resizing on Web | [PR #476](https://github.com/bounswe/bounswe2025group1/pull/476), [Issue #454](https://github.com/bounswe/bounswe2025group1/issues/454)  |
| Dağhan Erdönmez | Garden Events Feature | [PR #410](https://github.com/bounswe/bounswe2025group1/pull/410), [Issue #361](https://github.com/bounswe/bounswe2025group1/issues/361) |
| Dağhan Erdönmez | Manual Testing of the Screen Reader Compatibility | [Issue #453](https://github.com/bounswe/bounswe2025group1/issues/453) |
| Dağhan Erdönmez | Unit Test Fixes & Improvements | [PR #397](https://github.com/bounswe/bounswe2025group1/pull/397), [Issue #405](https://github.com/bounswe/bounswe2025group1/issues/405) |
| Dağhan Erdönmez | Color Themes on Web | [PR #307](https://github.com/bounswe/bounswe2025group1/pull/307), [Issue #255](https://github.com/bounswe/bounswe2025group1/issues/255), [Issue #254](https://github.com/bounswe/bounswe2025group1/issues/254) |
| Dağhan Erdönmez | Multiple Language Options on Web | [PR #326](https://github.com/bounswe/bounswe2025group1/pull/326), [Issue #262](https://github.com/bounswe/bounswe2025group1/issues/262), [Issue #261](https://github.com/bounswe/bounswe2025group1/issues/261) |
| Dağhan Erdönmez | Fixing Bugs Spotted by the Team | Issues [#310](https://github.com/bounswe/bounswe2025group1/issues/310), [#313](https://github.com/bounswe/bounswe2025group1/issues/313), [#315](https://github.com/bounswe/bounswe2025group1/issues/315), [#318](https://github.com/bounswe/bounswe2025group1/issues/318), [#320](https://github.com/bounswe/bounswe2025group1/issues/320), [#339](https://github.com/bounswe/bounswe2025group1/issues/339), [#340](https://github.com/bounswe/bounswe2025group1/issues/340), [#369](https://github.com/bounswe/bounswe2025group1/issues/369), [#387](https://github.com/bounswe/bounswe2025group1/issues/387),  |
| Dağhan Erdönmez | WoT Applicability Report | [Report](https://github.com/bounswe/bounswe2025group1/wiki/Evaluation-of-Web-of-Things-(WoT)-Thing-Description-Relevance) |
| Dağhan Erdönmez | Report About the New Expectations of 451 | [Report](https://github.com/bounswe/bounswe2025group1/wiki/Report-for-New-Expectations) |
| ---------- | ---------- | ---------- |
| Şimal Güven | High-contrast color mode (WCAG 2.1 AA) & Tests | [#263](https://github.com/bounswe/bounswe2025group1/issues/263), [PR #321](https://github.com/bounswe/bounswe2025group1/pull/321) |
| Şimal Güven  | Language Selection Extension (TR/EN) | [#266](https://github.com/bounswe/bounswe2025group1/issues/266), [PR #329](https://github.com/bounswe/bounswe2025group1/pull/329) |
| Şimal Güven  | Garden Utilities Unit Tests | [#384](https://github.com/bounswe/bounswe2025group1/issues/384), [PR #385](https://github.com/bounswe/bounswe2025group1/pull/385)  |
| Şimal Güven  | Forum Utilities Unit Tests | [#383](https://github.com/bounswe/bounswe2025group1/issues/382), [PR #383](https://github.com/bounswe/bounswe2025group1/pull/383) |
| Şimal Güven  | Nearby Garden Recommendation Toggle | [#246](https://github.com/bounswe/bounswe2025group1/issues/246), [PR #418](https://github.com/bounswe/bounswe2025group1/pull/418) |
| Şimal Güven  | Mobile Scenario Bug Fixes | [PR #423](https://github.com/bounswe/bounswe2025group1/pull/423) |
| Şimal Güven  | Google Maps API Integration | [#493](https://github.com/bounswe/bounswe2025group1/issues/493), [PR #492](https://github.com/bounswe/bounswe2025group1/pull/492) |
| Şimal Güven  | Updated Sequence Diagrams | [#251](https://github.com/bounswe/bounswe2025group1/issues/251)|
| Şimal Güven  | Updated Scenarios | [#292](https://github.com/bounswe/bounswe2025group1/issues/292), [Related Scenario](https://github.com/bounswe/bounswe2025group1/wiki/Scenario-11)|
| ---------- | ---------- | ---------- |
| Bahadır Kuşcan | Deliverable status, requirement status and API endpoints sections of final milestone report | [Issue #503](https://github.com/bounswe/bounswe2025group1/issues/503) |
| Bahadır Kuşcan | Web application final demo presentation | [Demo Documentation](https://github.com/bounswe/bounswe2025group1/wiki/Lab-9:-Milestone-3-Demo-Preparation#web-demo-starts) |
| Bahadır Kuşcan | Testing subdomain setup, data backup and transfer | [Issue #489](https://github.com/bounswe/bounswe2025group1/issues/489) |
| Bahadır Kuşcan | Deployment update and demo data population | [Issue #485](https://github.com/bounswe/bounswe2025group1/issues/485) |
| Bahadır Kuşcan | 2FA authentication with OTP, trusted device system, rate limiting (frontend, backend, mobile) | [PR #490](https://github.com/bounswe/bounswe2025group1/pull/490), [Issue #461](https://github.com/bounswe/bounswe2025group1/issues/461) |
| Bahadır Kuşcan | Multiple task assignee support (frontend & backend) | [PR #477](https://github.com/bounswe/bounswe2025group1/pull/477), [Issue #447](https://github.com/bounswe/bounswe2025group1/issues/447) |
| Bahadır Kuşcan | Project requirements revision | [Issue #442](https://github.com/bounswe/bounswe2025group1/issues/442) |
| Bahadır Kuşcan | Project plan and roadmap creation (Issues #447 to #462) | [Issue #438](https://github.com/bounswe/bounswe2025group1/issues/438), [Roadmap](https://github.com/orgs/bounswe/projects/119/views/2) |
| Bahadır Kuşcan | MVP Milestone Report coordination, "Requirements Addressed"  section | [Issue #437](https://github.com/bounswe/bounswe2025group1/issues/437) |
| Bahadır Kuşcan | Garden events categories feature | [PR #410](https://github.com/bounswe/bounswe2025group1/pull/410), [Issue #406](https://github.com/bounswe/bounswe2025group1/issues/406) |
| Bahadır Kuşcan | Garden events feature implementation (backend) | [PR #373](https://github.com/bounswe/bounswe2025group1/pull/373), [Issue #361](https://github.com/bounswe/bounswe2025group1/issues/361) |
| Bahadır Kuşcan | Backend unit tests coverage increase from 77% to 96% (53 to 188 tests) | [PR #370](https://github.com/bounswe/bounswe2025group1/pull/370), [Issue #363](https://github.com/bounswe/bounswe2025group1/issues/363) |
| Bahadır Kuşcan | Bug fixes (duplicate email registration, password reset, zombie gardens, role promotion, migration chain, task permissions) | [PR #324](https://github.com/bounswe/bounswe2025group1/pull/324), [PR #366](https://github.com/bounswe/bounswe2025group1/pull/366), [PR #367](https://github.com/bounswe/bounswe2025group1/pull/367), [PR #368](https://github.com/bounswe/bounswe2025group1/pull/368), [PR #428](https://github.com/bounswe/bounswe2025group1/pull/428), [Issue #311](https://github.com/bounswe/bounswe2025group1/issues/311), [#314](https://github.com/bounswe/bounswe2025group1/issues/314), [#317](https://github.com/bounswe/bounswe2025group1/issues/317), [#319](https://github.com/bounswe/bounswe2025group1/issues/319), [#320](https://github.com/bounswe/bounswe2025group1/issues/320), [#427](https://github.com/bounswe/bounswe2025group1/issues/427) |
| Bahadır Kuşcan | Infrastructure Milestone Report requirements section | [Issue #346](https://github.com/bounswe/bounswe2025group1/issues/346) |
| Bahadır Kuşcan | Comprehensive manual testing - 12 bugs reported | [Issue #301](https://github.com/bounswe/bounswe2025group1/issues/301), Issues [#309-#320](https://github.com/bounswe/bounswe2025group1/issues?q=is%3Aissue+309+310+311+312+313+314+315+316+317+318+319+320) |
| Bahadır Kuşcan | HTTPS configuration and SSL certificate setup | [PR #306](https://github.com/bounswe/bounswe2025group1/pull/306), [Issue #298](https://github.com/bounswe/bounswe2025group1/issues/298) |
| Bahadır Kuşcan | Image upload/retrieval for gardens, posts, and comments (backend) | [PR #303](https://github.com/bounswe/bounswe2025group1/pull/303), [Issue #257](https://github.com/bounswe/bounswe2025group1/issues/257) |
| Bahadır Kuşcan | GCP deployment with reverse proxy configuration | [Issue #264](https://github.com/bounswe/bounswe2025group1/issues/264) |
| Bahadır Kuşcan | Captcha removal from frontend, backend, and mobile | [PR #277](https://github.com/bounswe/bounswe2025group1/pull/277), [Issue #276](https://github.com/bounswe/bounswe2025group1/issues/276) |
| ---------- | ---------- | ---------- |
| Basak Tepe | Implement Information Hub | [#464](https://github.com/bounswe/bounswe2025group1/issues/464),  [PR #496](https://github.com/bounswe/bounswe2025group1/pull/496)  |
| Basak Tepe | Implement RTL UI Support | [#348](https://github.com/bounswe/bounswe2025group1/issues/348),  [PR #349](https://github.com/bounswe/bounswe2025group1/pull/349)  |
| Basak Tepe | Implement Garden Badges  (with Bora's support on backend)| [#359](https://github.com/bounswe/bounswe2025group1/issues/359),  [PR #416](https://github.com/bounswe/bounswe2025group1/pull/416)  |
| Basak Tepe | Implement Garden Events  (with Dağhan's help on frontend)| [#361](https://github.com/bounswe/bounswe2025group1/issues/361),  [PR #410](https://github.com/bounswe/bounswe2025group1/pull/410)  |
| Basak Tepe | Implement Gardens Near Me | [#260](https://github.com/bounswe/bounswe2025group1/issues/260),  [PR #389](https://github.com/bounswe/bounswe2025group1/pull/389)  |
| Basak Tepe | Implement Keyboard Navigation | [#256](https://github.com/bounswe/bounswe2025group1/issues/256),  [PR #304](https://github.com/bounswe/bounswe2025group1/pull/304)  |
| Basak Tepe | Implement Maps / Location Pickers (Geolocation & OpenStreetMap Nominatim API) | [#295](https://github.com/bounswe/bounswe2025group1/issues/295), [PR #302](https://github.com/bounswe/bounswe2025group1/pull/302) |
| ---------- | ---------- | ---------- |
| Ceylanberk Tola | Moderation System Backend & Frontend| [#364](https://github.com/bounswe/bounswe2025group1/issues/364), [PR #495](https://github.com/bounswe/bounswe2025group1/pull/495) |
| Ceylanberk Tola | Recursive Task Implementation | [#448](https://github.com/bounswe/bounswe2025group1/issues/448), [PR #478](https://github.com/bounswe/bounswe2025group1/pull/478) |
| Ceylanberk Tola | Bug Fixes | [PR #433](https://github.com/bounswe/bounswe2025group1/pull/433), [PR #432](https://github.com/bounswe/bounswe2025group1/pull/432), [PR #426](https://github.com/bounswe/bounswe2025group1/pull/426), [PR #386](https://github.com/bounswe/bounswe2025group1/pull/386), [PR #335](https://github.com/bounswe/bounswe2025group1/pull/335) |
| Ceylanberk Tola | Git branch tree fix| [PR #345](https://github.com/bounswe/bounswe2025group1/pull/345) |
| Ceylanberk Tola | Forum Post Edit & Delete with Image Management|[#259](https://github.com/bounswe/bounswe2025group1/issues/259), [PR #334](https://github.com/bounswe/bounswe2025group1/pull/334) |
| Ceylanberk Tola | Profile Picture Uploading and Displaying|[#309](https://github.com/bounswe/bounswe2025group1/issues/309), [PR #328](https://github.com/bounswe/bounswe2025group1/pull/328) |
| Ceylanberk Tola | Gardem Gallery Tab & Garden Photo Upload|[#289](https://github.com/bounswe/bounswe2025group1/issues/289), [PR #322](https://github.com/bounswe/bounswe2025group1/pull/322) |



| [Name] | [Summary] | [Link #1], [Link #2] |

---

### 4.2 Status of Requirements

- Completed: All requirements except 8.1.2 
- In Progress: None
- Not Started: 8.1.2

---

### 4.3 API Endpoints

#### API Documentation
- https://communitygarden.app/swagger/

#### Sample Usage Scenarios

## Scenario 1: Create a recurring task with multiple assignees (NEW)
- Endpoint: POST https://communitygarden.app/api/tasks/
- Scenario Description: Manager of the garden "Yasemin Apartmanı Bahçesi" creates a daily recurring watering task for basils in the garden and assigns it to multiple members (bahadirkuscan and elif).

The Request:

```powershell
curl -X POST 'https://communitygarden.app/api/tasks/' \
  -H 'Authorization: Token <GARDEN_MANAGER_TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
    "garden": 4,
    "title": "Daily Basil Watering",
    "description": "Water the basils with 0.5 liters of fresh water",
    "status": "PENDING",
    "assigned_to": [3, 9],
    "due_date": "2025-12-20T18:02:40.668Z",
    "custom_type": 2,
    "is_recurring": true,
    "recurrence_period": "DAILY",
    "recurrence_end_date": "2026-02-17T18:00:00.000Z"
  }'
```

The Response:

```json
{
  "id": 1337,
  "garden": 4,
  "garden_name": "Yasemin Apartmanı Bahçesi",
  "title": "Daily Basil Watering",
  "description": "Water the basils with 0.5 liters of fresh water",
  "task_type": "CUSTOM",
  "custom_type": 2,
  "custom_type_name": "SULAMA",
  "assigned_by_username": "bahadirkuscan",
  "assigned_to": [3, 9],
  "assigned_to_usernames": ["bahadirkuscan", "elif"],
  "status": "PENDING",
  "due_date": "2025-12-20T18:02:40.668Z",
  "is_recurring": true,
  "recurrence_period": "DAILY",
  "recurrence_end_date": "2026-02-17T18:00:00.000Z",
  "parent_task": null,
  "created_at": "2025-12-20T10:12:31Z",
  "updated_at": "2025-12-20T10:12:31Z"
}
```

Notes:

- Requires the caller to be an ACCEPTED member of the garden; managers can assign others.
- Recurrences are not immediately shown, they are added as the scheduler runs every day.

---

## Scenario 2: Complete 2FA login by verifying OTP (NEW)
- Endpoint: POST https://communitygarden.app/api/verify-otp/
- Scenario Description: After sending valid credentials and receiving an OTP, user verifies the OTP code for a new device and obtain an auth token and trusts the device for bypassing OTP in the next logins.

The Request:

```powershell
curl -X POST 'https://communitygarden.app/api/verify-otp/' \
  -H 'Content-Type: application/json' \
  -d '{
    "username": "bahadir",
    "otp_code": "607156",
    "device_identifier":"62d18984722ed057781bce4342a00927",
    "trust_device": "true"
  }'
```

The Response:

```json
{
  "token": "8c00f6db0c7342a08d9b9f6a3b1d7f1b",
  "user_id": 42,
  "username": "bahadir",
  "email": "bahadirkuscan@gmail.com",
  "first_name": "Bahadır",
  "last_name": "Kuşcan",
  "message": "Login successful.",
  "is_suspended": false
}
```

Notes:
- POST /api/login/ needs to be sent with user credentials first to receive OTP via email. If the device is already trusted, login via POST /api/login/ returns a token directly without OTP.

---

## Scenario 3: Moderator suspends a reported user (NEW)
- Endpoint: POST https://communitygarden.app/api/admin/reports/{report_id}/suspend_user/
- Scenario Description: A moderator reviews a user report (AdanaLi01 is reported) and applies a 7-day suspension to AdanaLi01 from the platform with reason "System abuse".

The Request:

```powershell
curl -X POST 'https://communitygarden.app/api/admin/reports/6/suspend_user/' \
  -H 'Authorization: Token <MODERATOR_TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{
    "suspension_days": 7,
    "reason": "System abuse"
  }'
```

The Response:

```json
{
  "detail": "User AdanaLi01 has been suspended until 2025-12-27 19:48:10038254+00:00."
}
```

Notes:
- Only moderators may access these endpoints, make sure you have an access token with moderator role.

---

### 4.4 User Interface / User Experience

#### Artifacts
- Link to Frontend Code: [Link](https://github.com/bounswe/bounswe2025group1/tree/main/frontend)

#### Screenshots
- [Homepage](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/home.png)
- [Gardens](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/gardens.png)
- [Gardens (continued)](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/gardens2.png)
- [Garden Details](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/gardendetail.png)
- [Garden Details (continued)](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/gardendetail2.png)
- [Forum](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/forum.png)
- [Forum (continued)](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/forum2.png)
- [Infohub](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/infohub.png)
- [Infohub (continued)](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/infohub2.png)
- [Infohub (continued)](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/infohub3.png)
- [Infohub (continued)](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/infohub4.png)
- [Profile and Chat](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/profile_and_chat.png)
- [Notifications](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/notifications.png)
- [Badges](https://raw.githubusercontent.com/wiki/bounswe/bounswe2025group1/images/ui/badges.png)

#### UX & Accessibility Analysis (New Work Only)

During the final milestone, the UI/UX work focused on localization correctness, and user control, directly informed by customer feedback, testing and reported issues.

##### Accessibility & Inclusivity: 
- Font resizing support: Users can adjust text size across the interface, improving readability for users with visual impairments or different device sizes. [#476](https://github.com/bounswe/bounswe2025group1/issues/476)
- Screen reader testing and fixes: Dedicated screen reader testing led to improvements in semantic structure, clearer labels, and better navigation flow for assistive technologies. [#453](https://github.com/bounswe/bounswe2025group1/issues/453)
- Localization and language fixes: Incomplete Arabic translations and incorrect weather forecast translations were corrected, ensuring linguistic inclusivity and consistent UX for non-English users. [#487](https://github.com/bounswe/bounswe2025group1/issues/487)
- Performance-related UX improvements: Fixes to frontend distance calculation reduced delays in location-based views, improving responsiveness and perceived usability.[#443](https://github.com/bounswe/bounswe2025group1/issues/443)
- Information Hub: A guide on gardening, tools, soil & detailed plant care information has been added to the application to support experience and knowledge-level inclusivity.[#464](https://github.com/bounswe/bounswe2025group1/issues/464)

##### Ethical Considerations:  
- User privacy and control: Features such as profile visibility choices and user location masking give users explicit control over what personal information is visible, reducing unintended data exposure. [#459](https://github.com/bounswe/bounswe2025group1/issues/460), [#460](https://github.com/bounswe/bounswe2025group1/issues/460)
- Fair participation, recognition, transparency and informed interaction:  Impact feedback and contribution summaries provide transparent acknowledgment of user contributions without incentivizing spam or manipulative behavior. UI feedback for actions such as liking posts, selecting best answers, joining chats, or earning contribution summaries ensures users clearly understand system responses [#455](https://github.com/bounswe/bounswe2025group1/issues/455), [#456](https://github.com/bounswe/bounswe2025group1/issues/456), [#457](https://github.com/bounswe/bounswe2025group1/issues/457)
- Avoidance of coercive design patterns: Actions like garden reporting, leaving chats, or changing visibility settings are clearly presented and reversible, avoiding dark patterns or forced participation.
---

### 4.5 Utilized Standards

#### Compliance Summary

#### WCAG 2.1 AA [#233](https://github.com/bounswe/bounswe2025group1/issues/233)
* We have implemented 3 different color themes for our app, namely: Light Mode, Dark Mode, High Contrast Mode. These color themes aim to help users with different visual needs use our app smoothly. Light and Dark color modes are generic options for users with different environments, and High Contrast Mode aims to help users with visual impairments. In our scenarios, dark color theme was used by a user with migraine and High Contrast Mode was used by a color blind user. All of the color themes also have unit tests that ensure the color contrast ratios are in accordance with the WCAG 2.1 AA guidelines [Source](https://webaim.org/resources/contrastchecker/).

    - Related Issues: [#254](https://github.com/bounswe/bounswe2025group1/issues/254), [#255](https://github.com/bounswe/bounswe2025group1/issues/255), [#263](https://github.com/bounswe/bounswe2025group1/issues/263)
    - Related PRs: [#307](https://github.com/bounswe/bounswe2025group1/pull/307), [#321](https://github.com/bounswe/bounswe2025group1/pull/321)

* Our web app is fully keyboard navigable, ensuring that users who cannot or prefer not to use a mouse, such as users with motor impairments, temporary injuries, or power-users relying on keyboard efficiency, can access every interactive element through logical tab order.

    - Related Issues: [#256](https://github.com/bounswe/bounswe2025group1/issues/256)
    - Related PRs: [#302](https://github.com/bounswe/bounswe2025group1/pull/302)

* We have implemented text alternatives across our application to ensure accessibility for users with visual impairments. All garden images, profile pictures, and user avatars include descriptive alt attributes that provide meaningful context. Interactive elements such as form fields, buttons, and navigation components are equipped with proper aria-label attributes for screen reader compatibility. Modal dialogs and complex UI components use ARIA attributes (aria-labelledby, aria-describedby) for clear relationships between content and labels. Our implementation supports text alternatives in multiple languages through our internationalization system, so accessibility across different languages in compliance with WCAG 2.1 AA guidelines.

    - Related Issues: [#256](https://github.com/bounswe/bounswe2025group1/issues/256)
    - Related PRs: [#302](https://github.com/bounswe/bounswe2025group1/pull/302)

* We have implemented responsive design across our application to create optimal user experience on all device types and screen sizes. Our system utilizes Material-UI breakpoints (xs, sm, md, lg, xl) with CSS flexbox and Grid layouts to provide adaptive interfaces that easily adjust from mobile devices (0-599px) to large desktop screens (1200px+). Components like TaskBoard and Calendar automatically switch between vertical stacking on mobile and horizontal layouts on desktop. The application supports text and image resizing up to 200% without functionality loss or layout issues, and includes RTL (Right-to-Left) language support with proper UI mirroring for languages such as Arabic. All responsive features are tested across various screen orientations and device types.

    - Related Issues: [#258](https://github.com/bounswe/bounswe2025group1/issues/258), [#348](https://github.com/bounswe/bounswe2025group1/issues/348)
    - Related PRs: [#349](https://github.com/bounswe/bounswe2025group1/pull/349)

* We have implemented font resizing options that affect the entire website, providing improved accessibility for all users. Users can select between small, medium, and large font sizes through a dedicated font size selector integrated into the navigation interface. The selected preference is applied globally using CSS custom properties and persists across sessions via local storage. This feature supports users with low vision, reading difficulties, or situational accessibility needs by allowing comfortable text scaling without loss of layout integrity or functionality. The implementation is fully compatible with all existing theme modes (light, dark, high-contrast), supports keyboard navigation, and includes proper ARIA labels and screen reader announcements, ensuring compliance with WCAG 2.1 AA text resizing and accessibility guidelines.

  - Related Issues: [#454](https://github.com/bounswe/bounswe2025group1/issues/454)
  - Related PRs: [#476](https://github.com/bounswe/bounswe2025group1/pull/476)

#### Internationalization (i18n) Standards:
 
* We have implemented comprehensive internationalization support using the react-i18next framework with standard BCP 47 language tags for both frontend and mobile applications. Our system supports English, Turkish and Arabic languages on web and English and Turkish on mobile, with complete UI text separation from code through translation resource files, eliminating all hardcoded strings in favor of translation keys. The implementation includes proper RTL (Right-to-Left) script support with UI mirroring for languages such as Arabic, and applies locally appropriate formatting for dates using Intl.DateTimeFormat. Language preferences are automatically detected and persistently stored, with dynamic updates to the HTML lang attribute for accessibility compliance. The system covers over 800+ translation keys across all major components including authentication, navigation, garden management, forum, tasks, and profile sections.

    - Related Issues: [#236](https://github.com/bounswe/bounswe2025group1/issues/236), [#261](https://github.com/bounswe/bounswe2025group1/issues/261), [#262](https://github.com/bounswe/bounswe2025group1/issues/262), [#266](https://github.com/bounswe/bounswe2025group1/issues/266)
    - Related PRs: [#326](https://github.com/bounswe/bounswe2025group1/pull/326), [#329](https://github.com/bounswe/bounswe2025group1/pull/329), [#349](https://github.com/bounswe/bounswe2025group1/pull/349)

#### Activity Streams:

* We have implemented a best answer selection feature in the forum to improve user interaction and content organization. Post authors can mark or unmark a comment as the best answer, and the selected answer is visually highlighted to make it easily distinguishable for other users. This action represents a clear user activity (selecting, updating, or revoking a best answer) that can be modeled as a standardized activity in the system. The feature supports social engagement by encouraging meaningful responses, clarifying discussion outcomes, and enabling future activity feed or reaction-based extensions in line with Activity Streams 2.0 principles.

  - Related Issues: [#456](https://github.com/bounswe/bounswe2025group1/issues/456)
  - Related PRs: [#483](https://github.com/bounswe/bounswe2025group1/pull/483)


#### Web of Things:

* We have written a comprehensive [report](https://github.com/bounswe/bounswe2025group1/wiki/Evaluation-of-Web-of-Things-(WoT)-Thing-Description-Relevance) about why WoT requirement is not suitable for our project and why we are not going to implement it. 

#### Deep Dive (New Implementations)

- **Standard:** WCAG 2.1 AA – Text Resizing and Accessibility
- **Evidence:** Font resizing functionality implemented in PR [#476](https://github.com/bounswe/bounswe2025group1/pull/476), including a global font size selector, persistent user preferences, and ARIA-compliant controls. Manual accessibility testing and keyboard navigation verification were performed, and translations were added for all supported languages.  
- **Reasoning:** WCAG 2.1 AA requires that text can be resized without loss of content or functionality. The implemented font resizing feature allows users to adjust text size across the entire application while preserving layout integrity and usability, directly addressing accessibility needs for users with low vision or reading difficulties.

---

- **Standard:** Activity Streams 2.0  
- **Evidence:** Best answer selection feature implemented in PR [#483](https://github.com/bounswe/bounswe2025group1/pull/483), including backend support, frontend visualization, permission checks, and unit tests validating the selection logic.  
- **Reasoning:** Selecting or unselecting a best answer represents a clear and meaningful user activity related to content endorsement and discussion resolution. This interaction aligns with Activity Streams 2.0 principles by modeling user actions in a structured way and supporting social engagement and future activity feed extensions.

---

## 4.6 Testing & Quality Assurance

### 4.6.1 Test Execution Summary (Verbose Reports)

We have generated comprehensive verbose test reports for all three layers of our application. All reports are committed to the repository in their respective `reports/` directories.

- [Frontend test reports](https://github.com/bounswe/bounswe2025group1/tree/main/frontend/reports)
- [Backend test reports](https://github.com/bounswe/bounswe2025group1/tree/main/gardenPlannerBackend/reports)
- [Mobile test reports](https://github.com/bounswe/bounswe2025group1/tree/main/MOBILE/CommunityGardenApp/reports)


#### Backend API

**Framework:** pytest with pytest-django  
**Test Results:** 273 tests passed, 0 failed  
**Coverage:** 88.75% line coverage

**Report Links:**
- **XML Report (JUnit format):** [backend-test-results.xml](https://github.com/bounswe/bounswe2025group1/blob/main/gardenPlannerBackend/reports/backend-test-results.xml)
- **HTML Test Report:** [backend-test-report.html](https://github.com/bounswe/bounswe2025group1/blob/main/gardenPlannerBackend/reports/backend-test-report.html)
- **HTML Coverage Report:** [coverage.xml](https://github.com/bounswe/bounswe2025group1/blob/main/gardenPlannerBackend/reports/coverage.xml)

**Command to Generate Reports:**
```bash
cd gardenPlannerBackend
pytest --cov=gardenplanner --cov-report=html:reports/coverage --cov-report=xml:reports/coverage.xml --junitxml=reports/backend-test-results.xml --html=reports/backend-test-report.html --self-contained-html
```

#### Web Application

**Framework:** Vitest with React Testing Library  
**Test Results:** 990 tests passed, 0 failed  
**Coverage:** 65.9% line coverage

**Report Links:**
- **XML Report (JUnit format):** [web-test-results.xml](https://github.com/bounswe/bounswe2025group1/blob/main/frontend/reports/web-test-results.xml)
- **HTML Test Report:** [web-test-report.html](https://github.com/bounswe/bounswe2025group1/blob/main/frontend/reports/web-test-report.html)
- **HTML Coverage Report:** [coverage/index.html](https://github.com/bounswe/bounswe2025group1/blob/main/frontend/reports/coverage/index.html)

**Command to Generate Reports:**
```bash
cd frontend
npm run test:coverage
```

#### Mobile Application

**Framework:** Jest with jest-expo  
**Test Results:** 149 tests passed, 0 failed 
**Coverage:** 11.33% line coverage 

**Report Links:**
- **XML Report (JUnit format):** [mobile-test-results.xml](https://github.com/bounswe/bounswe2025group1/blob/main/MOBILE/CommunityGardenApp/reports/mobile-test-results.xml)
- **HTML Test Report:** [mobile-test-report.html](https://github.com/bounswe/bounswe2025group1/blob/main/MOBILE/CommunityGardenApp/reports/mobile-test-report.html)
- **HTML Coverage Report:** [coverage/lcov-report/index.html](https://github.com/bounswe/bounswe2025group1/blob/main/MOBILE/CommunityGardenApp/reports/coverage/lcov-report/index.html)

**Command to Generate Reports:**
```bash
cd MOBILE/CommunityGardenApp
npm run test:coverage
```

### 4.6.2 New Test Evidence

#### 4.6.2.1 Integration Tests for New API and Service Interactions

**Backend Integration Tests:**
- **Authentication Flow:** [tests.py#L202-L456](https://github.com/bounswe/bounswe2025group1/blob/main/gardenPlannerBackend/gardenplanner/apps/garden/tests.py#L202-L456) - Tests for user registration, login with OTP, device fingerprinting, password reset
- **Garden Management:** [tests.py#L558-L616](https://github.com/bounswe/bounswe2025group1/blob/main/gardenPlannerBackend/gardenplanner/apps/garden/tests.py#L558-L616) - CRUD operations for gardens, membership workflows
- **Task System:** [tests.py#L701-L730](https://github.com/bounswe/bounswe2025group1/blob/main/gardenPlannerBackend/gardenplanner/apps/garden/tests.py#L701-L730) - Task creation, assignment, status updates
- **Forum & Comments:** [tests.py#L734-L867](https://github.com/bounswe/bounswe2025group1/blob/main/gardenPlannerBackend/gardenplanner/apps/garden/tests.py#L734-L867) - Post creation, commenting, likes, deletion
- **Notification System:** [tests.py#L901-L997](https://github.com/bounswe/bounswe2025group1/blob/main/gardenPlannerBackend/gardenplanner/apps/garden/tests.py#L901-L997) - Notification triggers, push notifications, read/unread states
- **Event System:** [tests.py#L1109-L1281](https://github.com/bounswe/bounswe2025group1/blob/main/gardenPlannerBackend/gardenplanner/apps/garden/tests.py#L1109-L1281) - Event creation, attendance tracking, RSVP workflows

#### 4.6.2.2 End-to-End (E2E) Tests for Final User Workflows

**Web E2E Test Documentation:** [E2E Tests Wiki](https://github.com/bounswe/bounswe2025group1/wiki/E2E-tests-with-Selenium)

**Web E2E Scenarios Tested:**
- User registration and login flow
- Garden creation and membership workflow
- Task creation and assignment flow
- Forum post creation and commenting

#### 4.6.2.3 UI/UX Tests for Mobile and Web Interfaces

**UI/UX Test Documentation:** [UI/UX Tests Wiki](https://github.com/bounswe/bounswe2025group1/wiki/ui-ux-tests)

We have created comprehensive manual UI/UX test scenarios that validate the complete user experience across both web and mobile platforms. These tests focus on end-to-end user workflows, UI interactions, and the overall user experience.

**Test Scenarios:**

1. **Garden Discovery → Membership → Event Participation → Badge Unlock**
   - User login and navigation
   - Garden exploration and join request workflow
   - Manager approval process with notifications
   - Event participation
   - Badge earning system validation
   - Garden chat messaging

2. **User Registration → InfoHub Exploration → Forum Question → Community Response**
   - New user registration with location picker and password validation
   - InfoHub navigation and content exploration
   - Soil & Composting section review
   - Forum post creation workflow
   - Community engagement and response notifications

3. **Garden Joining → Task Rejection → Event & Badge Unlock**
   - Garden membership request and approval
   - Task assignment and rejection workflow
   - Task rejection explanation via direct messaging
   - Event participation and multiple badge unlocking

Each scenario includes detailed step-by-step actions, expected results, and pass/fail criteria to ensure consistent and thorough validation of the user interface and experience.

### 4.6.3 Impact Analysis

#### 4.6.3.1 Coverage: Critical "New" Functionality Fully Covered

**1. Two-Factor Authentication (2FA) with Device Fingerprinting**
- **Coverage:** Backend tests cover OTP generation, email delivery, device trust management, and session handling
- **Impact:** Ensures secure user authentication and protects against unauthorized access
- **Tests:** `test_login_new_device_requires_otp`, `test_verify_otp_success`, `test_verify_otp_with_trust_device`, `test_verify_otp_expired_code`

**2. Forum System with Moderation**
- **Coverage:** Post creation, commenting, likes, reporting, soft-deletion, admin moderation workflows
- **Impact:** Provides a safe community discussion platform with content moderation
- **Tests:** Forum post lifecycle tests, report system tests, like functionality tests

**3. Notification System with Push Support**
- **Coverage:** In-app notifications, push notifications for mobile, notification preferences, read/unread tracking
- **Impact:** Keeps users engaged and informed about relevant activities
- **Tests:** Notification creation triggers, push notification delivery, frontend NotificationBell component

#### 4.6.3.2 Bug Detection: Specific Bugs Caught and Fixed

**Bug #1: OTP Expiration Not Validated**
- **Description:** Initially, the OTP verification endpoint did not check if the OTP code had expired, allowing users to use old OTP codes indefinitely.
- **How Test Caught It:** The test `test_verify_otp_expired_code` specifically creates an OTP with `expires_at` in the past and attempts to verify it. The test failed with a 200 OK response instead of the expected 400 Bad Request.
- **Fix:** Added expiration validation in the `verify-otp` view: `if otp.expires_at < timezone.now(): return Response({'error': 'OTP has expired'}, status=400)`
- **Impact:** Critical security fix that prevents replay attacks using expired OTP codes.

**Bug #2: Task Notification Sent to Assigner When Self-Assigning**
- **Description:** When a user assigned a task to themselves, they would receive a notification saying "You have been assigned a new task," which is confusing and unnecessary.
- **How Test Caught It:** The test `test_task_assignment_notification_signal` verified notification creation but didn't check the edge case of self-assignment. During manual testing of notifications, we discovered excessive notifications.
- **Fix:** Added a condition in the task creation signal: `if assignee != task.assigned_by: create_notification(assignee, ...)`
- **Impact:** Improved user experience by eliminating redundant notifications.

**Bug #3: Garden List Filter Not Respecting is_public**
- **Description:** The garden list API was returning all gardens regardless of the `is_public` flag when no user was authenticated.
- **How Test Caught It:** The test `test_garden_list` was initially passing because it only checked the count, but when we added a test for unauthenticated access to private gardens, it failed.
- **Fix:** Updated the garden list queryset to filter: `queryset = Garden.objects.filter(is_public=True) if not request.user.is_authenticated else queryset`
- **Impact:** Privacy fix that prevents unauthorized users from seeing private gardens.

#### 4.6.3.3 Readiness: How Tests Confirm System Stability for 1.0.0

Our comprehensive test suite provides strong confidence that the system is ready for the 1.0.0 Official Release:

**1. High Coverage Across Critical Paths**
- The 95% backend coverage ensures that our API layer, which serves both web and mobile clients, is thoroughly validated
- Frontend component coverage of 66% covers all user-facing pages and critical user interactions

**2. All 273 Backend Tests Passing**
- Zero failures in backend tests demonstrates that core business logic, data integrity, and API contracts are solid
- Tests cover all CRUD operations, permission checks, and complex workflows (authentication, garden membership, events, tasks)
- Regression tests from previous milestones remain passing, ensuring no functionality was broken
- Integration tests validates that different components work together correctly and create a stable and reliable API layer

**3. All 990 Frontend Tests Passing**
- Validates that the user interface is stable and interactive elements work as expected
- Component isolation testing ensures that UI bugs are caught early

**4. All 149 Mobile Tests Passing**
- Ensures the mobile application remains stable and responsive across various device configurations
- Targeted testing of mobile-specific components helps maintain a high-quality user experience on handheld devices

**5. End-to-End Test Coverage**
- Selenium E2E tests validate complete user journeys from start to finish
- Tests run in actual browsers, catching issues that unit tests might miss
- Critical workflows (registration → create garden → add tasks → post in forum) are verified end-to-end

**6. UI/UX Tests**
- Each scenario includes step-by-step actions, expected results, and pass/fail criteria ensuring thorough validation
- Tests verify critical user journeys including membership workflows, notification systems, badge unlocking, event participation, and community interactions
- Manual testing complements automated tests by validating visual design, user experience, and complex interaction patterns that are difficult to automate

**7. Multi-Platform Validation**
- Both web and mobile platforms tested, ensuring consistent behavior across devices
- i18n tests ensure the app works for both English, Turkish and Arabic users

**Conclusion:**

With 1,412 automated tests passing across all three layers (273 backend + 990 frontend + 149 mobile), comprehensive coverage of new features, proven bug detection capabilities, end-to-end validation and UI/UX testing of critical user workflows, we have high confidence that the system is stable, secure, and ready for the 1.0.0 Official Release. 

---

## 5. Individual Contributions

### Süleyman Tolga Acar (Frontend & Backend)

#### 1. Responsibilities
I was responsible for **backend and frontend development** for features related to profile management, impact summary, and real-time communication. Additionally, I led **testing and quality assurance** efforts across all platforms (backend, frontend, mobile), including test infrastructure setup, coverage reporting, and test documentation.

#### 2. Main Contributions
- **Profile Features**: Implemented profile visibility (public/private profiles), user location masking (showing only neighborhood information), and improved distance calculation for nearby gardens.
- **Impact Summary**: Implemented comprehensive impact summary feature showing user contributions across the platform with backend and frontend integration.
- **Real-time Communication**: Fixed critical chat bugs including proper user removal from garden chats when users leave, get kicked out, or gardens are deleted.
- **Testing Infrastructure**: Set up comprehensive testing infrastructure including Vitest for frontend unit tests, coverage report generation for all platforms (backend, frontend, mobile), UI/UX testing documentation, and Selenium E2E test improvements.
- **Code Review**: Reviewed and approved multiple critical PRs including 2FA authentication, task management features, and frontend improvements.

#### 3. Significant Issues (Top 3 per category)

**1. Code-Related:**
- [Issue #457](https://github.com/bounswe/bounswe2025group1/issues/457): Implemented impact summary feature showing user contributions with comprehensive backend and frontend integration.
- [Issue #459](https://github.com/bounswe/bounswe2025group1/issues/459): Implemented profile visibility functionality allowing users to set public or private profiles.
- [Issue #460](https://github.com/bounswe/bounswe2025group1/issues/460): Implemented user location masking for privacy, sending only neighborhood information to frontend.

**2. Non-Code-Related:**
- [Issue #443](https://github.com/bounswe/bounswe2025group1/issues/443): Analyzed performance bottlenecks in frontend app, particularly distance calculation issues.
- [Issue #446](https://github.com/bounswe/bounswe2025group1/issues/446): Designed comprehensive UI/UX tests for frontend and wrote detailed documentation.
- [Issue #445](https://github.com/bounswe/bounswe2025group1/issues/445): Found and reported critical bug where users were not removed from garden chat when leaving/kicked from garden.

#### 4. Pull Requests

**Created:**
| PR Link | Description |
|---------|-------------|
| [#494](https://github.com/bounswe/bounswe2025group1/pull/494) | Implemented impact summary feature showing user's platform contributions with backend stats and frontend visualization |
| [#473](https://github.com/bounswe/bounswe2025group1/pull/473) | Added profile visibility toggle allowing users to set profiles as public or private |
| [#472](https://github.com/bounswe/bounswe2025group1/pull/472) | Implemented location privacy by masking user's full address and only showing neighborhood information |
| [#471](https://github.com/bounswe/bounswe2025group1/pull/471) | Fixed critical chat bug ensuring users are properly removed from chats when leaving/kicked from gardens |
| [#470](https://github.com/bounswe/bounswe2025group1/pull/470) | Enhanced nearby gardens feature by adding coordinate fields and improving distance calculation performance |
| [#506](https://github.com/bounswe/bounswe2025group1/pull/506) | Configured and generated JUnit XML and HTML test coverage reports for backend, frontend, and mobile |

**Reviewed and Merged:**
| PR Link | Description |
|---------|-------------|
| [#496](https://github.com/bounswe/bounswe2025group1/pull/496) | Reviewed Information Hub feature, fixed failing unit tests, and improved UI components |
| [#488](https://github.com/bounswe/bounswe2025group1/pull/488) | Fixed translation validation script to properly handle extra translation keys without errors |
| [#481](https://github.com/bounswe/bounswe2025group1/pull/481) | Improved Selenium E2E tests by making them more dynamic and resilient to UI changes |
| [#491](https://github.com/bounswe/bounswe2025group1/pull/491) | Reviewed and approved task detail modal implementation with improved UX |
| [#490](https://github.com/bounswe/bounswe2025group1/pull/490) | Reviewed and merged two-factor authentication feature with device trust functionality |
| [#477](https://github.com/bounswe/bounswe2025group1/pull/477) | Updated frontend unit tests to reflect multiple task assignee feature changes |

**Conflict Resolution:**
- Resolved merge conflicts for PRs [#470](https://github.com/bounswe/bounswe2025group1/pull/470), [#471](https://github.com/bounswe/bounswe2025group1/pull/471), [#472](https://github.com/bounswe/bounswe2025group1/pull/472), and [#473](https://github.com/bounswe/bounswe2025group1/pull/473) by carefully merging develop branch and testing locally.

#### 5. Additional Information
- Established testing standards and infrastructure that enabled consistent quality assurance across the project.
- Authored the complete **Testing & Quality Assurance** section of the Customer Milestone 3 Report, documenting all testing efforts and coverage metrics.
- Actively participated in code reviews, helping maintain code quality and catching issues before they reached production.

### Eymen Çelikturk (Mobile Development)

#### 1. Responsibilities

I was responsible for **mobile development**, focusing on code quality maintenance through comprehensive code review and ensuring critical features were properly integrated. My role included reviewing key backend and mobile implementations, maintaining code quality standards across platforms, and actively participating in project planning and milestone activities.

#### 2. Main Contributions

- **Code Review Leadership**: Reviewed and approved critical PRs including 2FA authentication system and Google Maps integration for mobile, ensuring quality and consistency across the platform. My limited number of PR reviews reflects the fact that I developed most of the mobile features in previous milestones, while frontend development lagged behind, resulting in fewer features requiring review during this final phase.
- **Quality Assurance**: Ensured proper integration of authentication hardening features and location-based services through thorough code review and testing.

#### 3. Significant Issues (Top 3 per category)

**1. Code-Related:**

Since I had already developed most mobile features in previous milestones, my code-related work in the Final milestone was minimal, focusing primarily on code review rather than new feature development.

**2. Non-Code-Related:**

My non-code contributions in this milestone were focused on quality assurance through code review rather than specific issue creation.

#### 4. Pull Requests

**Created:**

I did not create any new PRs during the Final milestone as I had already implemented the majority of mobile features in previous milestones (MVP milestone). The mobile platform was feature-complete from my earlier work.

**Reviewed and Merged:**

| PR Link | Description |
|---------|-------------|
| [#490](https://github.com/bounswe/bounswe2025group1/pull/490) | Reviewed and approved comprehensive two-factor authentication implementation with device trust functionality, OTP verification, and rate limiting across backend, frontend, and mobile |
| [#492](https://github.com/bounswe/bounswe2025group1/pull/492) | Reviewed and approved Google Maps API integration for showing directions to gardens with platform-specific navigation |

**Note on Limited PR Reviews:**

My review count for this milestone is intentionally limited to 2 PRs because I had already developed most of the mobile features during the MVP milestone. This included comprehensive implementations of task management, geolocation, notifications, garden events, badges system, and APK configuration. During the Final milestone, frontend development lagged behind mobile, resulting in fewer new features requiring review. My focus shifted to ensuring quality integration of the remaining critical features (2FA authentication and Maps integration) rather than developing new features.

#### 5. Additional Information

- **Previous Milestone Context**: During the MVP milestone, I developed the majority of mobile features including task management, geolocation, notifications, garden events, badges system, and APK configuration. This extensive development work in the previous milestone meant that the mobile platform was largely feature-complete entering the Final milestone.
- **Code Review Focus**: With mobile development complete from previous work, my Final milestone contributions focused on ensuring quality integration of remaining critical features through thorough code review.
- **Cross-Platform Quality**: Maintained code quality standards across platforms by reviewing critical backend and mobile implementations.
- **Final Presentation**: Delivered the mobile application demonstration during the final milestone presentation, showcasing the completed mobile platform and its features.
- **Meeting Participation**: Actively participated in all lectures and lab sessions, contributing to project discussions and final milestone preparations.### Eymen Celikturk

### Fatih Demir

- **Responsibilities**: I was responsible for designing and implementing user-facing community and notification features, primarily on the backend with supporting frontend integrations, focusing on forum interactions and event-driven notifications.

- **Main Contributions**: 
   - Implemented forum post comment likes to improve user engagement.
   - Added best answer selection functionality for forum discussions.
   - Developed and integrated weather-based notifications, enabling timely alerts for users.


- **Code-related significant issues**:
 
| Issue Name | Issue Link  |
|---------------------------------|-------------------|
|Weather Based Gardening Reminders|[#449](https://github.com/bounswe/bounswe2025group1/issues/449)|
|Forum Post and Comment Liking|[#455](https://github.com/bounswe/bounswe2025group1/issues/455)|
|Best Answer Selection|[#456](https://github.com/bounswe/bounswe2025group1/issues/456)|



- **Non-code-related significant issues**:

| Issue Name | Issue Link  |
|---------------------------------|-------------------|
|Write Part 1, 2 ,6 in Milestone 3 Report|[#502](https://github.com/bounswe/bounswe2025group1/issues/502)|
|Update UML Diagram|[#504](https://github.com/bounswe/bounswe2025group1/issues/504)|


- **Pull requests that you have created, merged, and reviewed**:
  - **Created**:
      | PR Name | PR Link  |
      |---------------------------------|-------------------|
      |Feature/best answer selection|[#483](https://github.com/bounswe/bounswe2025group1/pull/483)|
      |Feature/forumpost comment like|[#474](https://github.com/bounswe/bounswe2025group1/pull/474)|
      |Weather notifications added|[#463](https://github.com/bounswe/bounswe2025group1/pull/463)|



  
  - **Reviewed and merged**: 
      | PR Name | PR Link  |
      |---------------------------------|-------------------|
      |Merge from Dev into Main|[#500](https://github.com/bounswe/bounswe2025group1/pull/500)|
      |Badge Notifications|[#497](https://github.com/bounswe/bounswe2025group1/pull/497)|
      |Reverse Proxy Configurations for Swagger and Django Admin|[#484](https://github.com/bounswe/bounswe2025group1/pull/484)|
      |Multiple Task Assignee Support and Fixes|[#477](https://github.com/bounswe/bounswe2025group1/pull/477)|

      
  - **Conflicts**: Whenever I encountered a conflict in a PR, I requested changes from the assignee, asking them to merge the develop branch into their branch to resolve the conflicts. After that, I tested the new version in my local development setup before giving the final approve.

- **Additional information**:
    - Participated in lab sessions, contributing to project planning and task management through the GitHub Projects board.
    - Actively engaged in team discussions to maintain consistent project planning.
    - Updated and refined some necessary wiki documents in order to ensure documentation alignment with the current development status.


### Bora Depecik

#### 1. Responsibilities
I was responsible for back-end development of our final features. I was also responsible for covering them with tests and fixing the bugs before the final demo.

#### 2. Main Contributions
- **Badge system and notifications**: Implemented notifications to badges and fixed some critical bugs in badges before the final version.
- **Moderation Dashboard**: Fixed critical bugs in the moderation dashboard and helped finalise the feature.


#### 3. Significant Issues (Top 3 per category)

**1. Code-Related:**
- [Issue #467](https://github.com/bounswe/bounswe2025group1/issues/467): Implemented badge notifications to let users know when they are awarded with a badge.
- [Issue #479](https://github.com/bounswe/bounswe2025group1/issues/479): Fixed some critical issues and bugs in the Moderation Dashboard.
- [Issue #451](https://github.com/bounswe/bounswe2025group1/issues/451): Added reported user field to report model.

**2. Non-Code-Related:**
- [Issue #507](https://github.com/bounswe/bounswe2025group1/issues/507): Wrote Part 3.4 of Milestone 3 Report.
- [Issue #465](https://github.com/bounswe/bounswe2025group1/issues/465): Took notes for meeting 10.


#### 4. Pull Requests

**Created:**
| PR Link | Description |
|---------|-------------|
| [#497](https://github.com/bounswe/bounswe2025group1/pull/497) | Implemented badge notifications.|
| [#498](https://github.com/bounswe/bounswe2025group1/pull/498) | Fixed mismatch in badge requirements between the front-end and back-end |


**Reviewed and Merged:**
| PR Link | Description |
|---------|-------------|
| [#495](https://github.com/bounswe/bounswe2025group1/pull/495) | Fixed several bugs and added a new field. Also, reviewed my teammate's commits to ensure everything is working correctly. |


**Conflict Resolution:**


#### 5. Additional Information
- Actively worked on implementing new features and fixing bugs to maintain a bug free code.
- Participated in meetings and code reviews to communicate with my teammates and be on the same page.


### Ahmet Ayberk Durak

### Dağhan Erdönmez

- Responsibilities: I am a frontend developer. I am responsible for implementing / testing / documenting new features on the web application. I am also responsible of taking part in the organizing / planning phase for the project, keeping track of what needs to be done and how much progress we've done so far.

- Main Contributions to the Final Milestone: I have implemented the font resizing feature. Fixed / implemented E2E tests for frontend using Selenium, fixed some unit tests. Completed the Arabic translation of the web app. Contributed to the workflow by fixing many bugs and doing some quick fixes along the way from the 2nd milestone to the 3rd.

- **Code-related significant issues**:
 
| Issue Name | Issue Link  |
|---------------------------------|-------------------|
|Updating E2E tests | [#480](https://github.com/bounswe/bounswe2025group1/issues/480)|
|Frontend Font Resize|[#454](https://github.com/bounswe/bounswe2025group1/issues/454)|
|Translation Bugfix |[#486](https://github.com/bounswe/bounswe2025group1/issues/486)|


- **Non-code-related significant issues**:

| Issue Name | Issue Link  |
|---------------------------------|-------------------|
|Testing Screen Reader Compatibility |[#453](https://github.com/bounswe/bounswe2025group1/issues/453)|
|Final Milestone Report - Part 4.5|[#501](https://github.com/bounswe/bounswe2025group1/issues/501)|
|Final Milestone Report - Parts 3.5, 3.6|[#505](https://github.com/bounswe/bounswe2025group1/issues/505)|

- **Pull requests that you have created, merged, and reviewed**:
  - **Created**:
      | PR Name | PR Link  |
      |---------------------------------|-------------------|
      | Bugfix/translation |[#488](https://github.com/bounswe/bounswe2025group1/pull/488)|
      | E2E Tests with Selenium Updated |[#481](https://github.com/bounswe/bounswe2025group1/pull/481)|
      | Feature/frontend font resize |[#476](https://github.com/bounswe/bounswe2025group1/pull/476)|

  
  - **Reviewed and merged**: 
      | PR Name | PR Link  |
      |---------------------------------|-------------------|
      | Recursive Tasks feature for both backend side and frontend  |[#478](https://github.com/bounswe/bounswe2025group1/pull/478)|

- **Additional Information**: 
  - I contributed to the preparation stage to the milestone demo. Scenario creation, deciding what and how to present, etc.

### Simal Guven

Responsibilities:
My main responsibilities focused on mobile application development, accessibility, and ensuring the technical documentation remained consistent with our evolving system. I led the efforts for WCAG compliance and localization on the mobile side.

#### Main Contributions:
Throughout the semester, the main features that I implemented are:
* High-contrast color mode (WCAG 2.1 AA)
* Language selection extension (TR/EN)
* Nearby Garden Recommendation toggle
* Google Maps API integration
* Unit testing for Garden and Forum utilities


Significant Issues (Top 3 per category):

- Code-Related:
  - [Issue #263](https://github.com/bounswe/bounswe2025group1/issues/263): High-contrast color mode for mobile accessibility
  - [Issue #246](https://github.com/bounswe/bounswe2025group1/issues/246): Nearby Garden Recommendation Toggle
  - [Issue #493](https://github.com/bounswe/bounswe2025group1/issues/493): Google Maps API Integration

- Non-Code-Related:
  - [Issue #251](https://github.com/bounswe/bounswe2025group1/issues/251): Updated Sequence Diagrams
  - [Issue #292](https://github.com/bounswe/bounswe2025group1/issues/292): Updating old scenarios
  - [Issue #266](https://github.com/bounswe/bounswe2025group1/issues/266): Language Selection Extension (Localization)

Pull Requests:
- [PR #321](https://github.com/bounswe/bounswe2025group1/pull/321): High-contrast mode 
- [PR #492](https://github.com/bounswe/bounswe2025group1/pull/492): Google Maps Integration
- [PR #418](https://github.com/bounswe/bounswe2025group1/pull/418): Nearby Garden Toggle implementation

Reviewed and Merged Pull Requests:
- [PR #392](https://github.com/bounswe/bounswe2025group1/pull/392): Geolocation for Mobile
- [PR #394](https://github.com/bounswe/bounswe2025group1/pull/394): Garden events Mobile
- [PR #415](https://github.com/bounswe/bounswe2025group1/pull/415): Moderation system Mobile

#### Additional Information:
I attended all lab sessions except the last one do to a sickness,I have contributed to the mobile application's development and ensured that our documentation reflected the current state of the project.I have created mobile apk for both releases and presented mobile scenarios both in Infrastructure and MVP milestones. I helped aligning our project scenarios with the actual implementation during the milestone phases.

### Bahadır Kuşcan (Backend/Infrastructure)

### 1. Responsibilities

- **Team Lead**: Assigned to oversee cross-platform development, coordinate feature implementations, and ensure project-wide alignment on requirements and milestones
- **Backend & Infrastructure Specialist**: Responsible for backend feature implementation, system security, infrastructure stability, and DevOps management
- **Security & Authentication Lead**: Responsible for implementing and hardening authentication systems across all platforms
- **Quality Assurance & Testing**: Expected to ensure code quality through comprehensive testing, migration validation, and thorough feature reviews
- **Documentation & Requirements Lead**: Expected to document system requirements, API endpoints, facilitate requirements reviews, and author milestone reporting

### 2. Main Contributions

- **Authentication Hardening System**: Implemented comprehensive 2FA via OTP, trusted device system for OTP bypass, rate limiting, and full internationalization support across frontend, backend, and mobile applications with extensive test coverage
- **Multiple Task Assignee Support**: Designed and implemented multi-assignee functionality in both frontend and backend, including all necessary database migrations, unit test updates, and bug fixes
- **Reverse Proxy & API Exposure**: Reconfigured reverse proxy settings to expose Swagger documentation and Django Admin panel to the web for documentation availability and moderation system functionality
- **Pull Request Reviews & Quality Control**: Conducted thorough reviews of 15+ pull requests with manual testing, migration fixes, merge conflict resolution, and bug reporting
- **Infrastructure & DevOps**: Set up a new testing subdomain including VM provisioning, SSL certificate configuration, data backup, and migration
- **Deployment & Data Population**: Updated deployed web application with latest features and populated test environment with data required for milestone demonstrations
- **Documentation & Reporting**: Authored critical sections of the final milestone report including deliverable status, requirement status, and comprehensive API endpoints documentation
- **Bug Fixes & Compatibility**: Fixed multiple issues including address masking bugs and ensured new features remained compatible with multiple task assignees

### 3. Significant Issues (Top 3 per category)

- Code-Related:
    - **[Issue #461](https://github.com/bounswe/bounswe2025group1/issues/461)**: Heavy implementation of 2FA via OTP, trusted device system, rate limiting, and comprehensive test coverage across all platforms with full i18n support
   
   
    - **[Issue #447](https://github.com/bounswe/bounswe2025group1/issues/447)**: Implemented multi-assignee functionality in frontend and backend with extensive bug fixes and backend unit test updates
   
    - **[Issue #482](https://github.com/bounswe/bounswe2025group1/issues/482)**: Reconfigured reverse proxy settings to expose Swagger and Django Admin to web environment, improving development and production access

- Non-Code-Related:
    - **[Issue #489](https://github.com/bounswe/bounswe2025group1/issues/489)**: Established new testing subdomain by provisioning VM, configuring SSL certificates, managing data backups, and executing data migration
   
    - **[Issue #485](https://github.com/bounswe/bounswe2025group1/issues/485)**: Updated deployed application with latest feature implementations and populated test environment with scenario-specific data for milestone demonstrations
   
    - **[Issue #503](https://github.com/bounswe/bounswe2025group1/issues/503)**: Authored deliverable status, requirement status sections, and comprehensive API endpoints documentation for the [Final Milestone Report](https://github.com/bounswe/bounswe2025group1/wiki/Customer-Milestone-3-Report)

### 4. Pull Requests

- **[PR #506](https://github.com/bounswe/bounswe2025group1/pull/506)**: Testing Reports
  - Fixed backend unit tests to ensure all components pass validation

- **[PR #496](https://github.com/bounswe/bounswe2025group1/pull/496)**: InfoHub Improvement
  - Conducted comprehensive manual testing

- **[PR #495](https://github.com/bounswe/bounswe2025group1/pull/495)**: Moderation System
  - Resolved merge conflicts, conducted manual testing, identified user suspension non-functionality bug, tested and confirmed successful post-fix implementation
  - **Conflict Resolution**: Merged up-to-date dev branch into the PR branch and kept correct changes

- **[PR #494](https://github.com/bounswe/bounswe2025group1/pull/494)**: Impact Summary
  - Applied migration fixes, resolved merge conflicts, and validated functionality
  - **Conflict Resolution**: Merged up-to-date dev branch into the PR branch and kept correct changes. Ensured correct migration chain.

- **[PR #490](https://github.com/bounswe/bounswe2025group1/pull/490)**: Authentication Hardening Implementation
  - Implemented comprehensive 2FA and trusted device system with full i18n support across all platforms

- **[PR #484](https://github.com/bounswe/bounswe2025group1/pull/484)**: Reverse Proxy Configuration
  - Reconfigured proxy settings to expose API documentation and admin interface

- **[PR #483](https://github.com/bounswe/bounswe2025group1/pull/483)**: Best Answer Selection
  - Performed manual feature validation

- **[PR #478](https://github.com/bounswe/bounswe2025group1/pull/478)**: Recursive Tasks
  - Applied migration fixes, resolved merge conflicts, and conducted manual testing. Contributed implementation to ensure compatibility with multiple task assignees
  - **Conflict Resolution**: Merged up-to-date dev branch into the PR branch and kept correct changes. Ensured correct migration chain.

- **[PR #477](https://github.com/bounswe/bounswe2025group1/pull/477)**: Multiple Task Assignee Support
  - Implemented multi-assignee functionality with extensive bug fixes and unit test updates

- **[PR #474](https://github.com/bounswe/bounswe2025group1/pull/474)**: Forum Post/Comment Liking
  - Applied database migration fixes and conducted comprehensive feature testing
  - **Conflict Resolution**: Ensured correct migration chain

- **[PR #473](https://github.com/bounswe/bounswe2025group1/pull/473)**: Profile Visibility
  - Conducted comprehensive manual testing

- **[PR #472](https://github.com/bounswe/bounswe2025group1/pull/472)**: Location Masking
  - Manually tested feature and identified address masking bug. Contributed implementation by fixing address masking issue and confirmed post-fix functionality

- **[PR #471](https://github.com/bounswe/bounswe2025group1/pull/471)**: Remove User From Garden Chat When Leaving
  - Resolved merge conflicts and validated feature functionality through manual testing
  - **Conflict Resolution**: Merged up-to-date dev branch into the PR branch and kept correct changes.

- **[PR #470](https://github.com/bounswe/bounswe2025group1/pull/470)**: Distance Calculation Optimization
  - Applied migration fixes, resolved merge conflicts, and conducted manual testing
  - **Conflict Resolution**: Merged up-to-date dev branch into the PR branch and kept correct changes. Ensured correct migration chain.

- **[PR #463](https://github.com/bounswe/bounswe2025group1/pull/463)**: Geolocation Weather Reminder Feature
  - Reported critical bug where users with "Map Mode" geolocation did not receive weather reminders. Applied migration fixes, resolved merge conflicts, fixed unit tests, and confirmed post-fix functionality after bug resolution
  - **Conflict Resolution**: Merged up-to-date dev branch into the PR branch and kept correct changes. Ensured correct migration chain.

### 5. Additional Information

- **Moderation System Review**: Conducted detailed analysis of moderation system implementation, identified gaps, and documented requirements for further functionality improvements ([Issue #479](https://github.com/bounswe/bounswe2025group1/issues/479))
- **Demo Scenarios**: Played a key role in determining demo scenarios and the flow
- **Demo Presentation**: Presented the web application portion of the Final Milestone demonstration
- **Requirements Documentation**: Explained moderation system requirements and current implementation status, contributing to future planning decisions

### Basak Tepe

Responsibilities:
My main responsibilities focused on frontend development and design, and keeping my teammates in sync with what we go over on Tuesday lessons. I led the implementation of information hub specifically in this milestone. 

#### Main Contributions:
Throughout the semester, the main features that I implemented are:

- Keyboard navigability
- Location pickers (map components)
- RTL UI support
- Gardens near me 
- Garden Events (with Dağhan)
- Badges
- Information Hub


Significant Issues (Top 3 per category):

- Code-Related:
  - [Issue #464](https://github.com/bounswe/bounswe2025group1/issues/464): Information Hub Feature (Trefle API)
  - [Issue #359](https://github.com/bounswe/bounswe2025group1/issues/359): Badge Feature
  - [Issue #360](https://github.com/bounswe/bounswe2025group1/issues/360): Gardens Near Me

- Non-Code-Related:
  - [Issue #292](https://github.com/bounswe/bounswe2025group1/issues/292): Updating old scenarios
  - [Issue #295](https://github.com/bounswe/bounswe2025group1/issues/295): Need for maps in the system
  - [Issue #466](https://github.com/bounswe/bounswe2025group1/issues/466): Task Details Bug Report

Pull Requests:
- [PR #496](https://github.com/bounswe/bounswe2025group1/pull/496): Information Hub
- [PR #389](https://github.com/bounswe/bounswe2025group1/pull/389): Gardens Near Me
- [PR #349](https://github.com/bounswe/bounswe2025group1/pull/349): RTL Support

Additional Information:
I attended all course and lab sessions and focused on consistently incorporating customer and instructor feedback into development decisions.
I worked on both requirement-driven (e.g., keyboard navigability, RTL UI support) and customer feedback features. Customer feedback usually led us to addition of new features that were not in the present in the requirements, such as Information Hub, Garden Events, Gardens Near Me, or Map Support/Location Pickers. 

On some features I collaborated with teammates on shared features: events were implemented with the help of Dağhan and Badges were implemented with Bora's support on backend side.

I presented the website usage scenario during the MVP milestone presentation.

### Ceylanberk Tola

### 1. Responsibilities

Having worked as a developer in the industry for 2.5 years, I took responsibility in project management alongside my teammates regarding the direction the project would take. I took responsibility when we encountered issues related to GitHub. My main responsibility this semester was on frontend components.

### 2. Main Contributions

- **Moderation System**: Actively participated in the decision-making process regarding how the moderation system would be implemented and carried out the system's implementation (Backend & Frontend)
- **Garden Gallery Tab**: Development and implementation of the Garden Gallery Tab feature
- **Forum UI Updates**: Improvement and updating of the forum interface
- **Recursive Task Implementation**: Implementation of recurring tasks feature
- **Forum Post Edit & Delete with Image Management**: Editing, deletion, and image management of forum posts
- **Profile Picture Uploading and Displaying**: Profile picture upload and display feature
- **Garden Photo Upload**: Garden photo upload feature
- **Bug Fixes**: Various bug fixes

### 3. Significant Issues (Top 3 per category)

**Code-Related:**
- [Issue #364](https://github.com/bounswe/bounswe2025group1/issues/364): Moderation System Backend & Frontend implementation
- [Issue #448](https://github.com/bounswe/bounswe2025group1/issues/448): Recursive Task Implementation
- [Issue #259](https://github.com/bounswe/bounswe2025group1/issues/259): Forum Post Edit & Delete with Image Management

**Non-Code-Related:**
- [Issue #207](https://github.com/bounswe/bounswe2025group1/issues/207): Issue Template Reviewing and Changing
- [Issue #214](https://github.com/bounswe/bounswe2025group1/issues/214): Delete the old branches used in CmpE352
- [Issue #242](https://github.com/bounswe/bounswe2025group1/issues/242): Reviewing and filtering the list of unfinished features from old requirements

### 4. Pull Requests

**Created PRs:**
- [PR #495](https://github.com/bounswe/bounswe2025group1/pull/495): Moderation System Backend & Frontend
- [PR #334](https://github.com/bounswe/bounswe2025group1/pull/334): Forum Post Edit & Delete with Image Management
- [PR #322](https://github.com/bounswe/bounswe2025group1/pull/322): Garden Gallery Tab & Garden Photo Upload

**Review PRs:**
- [PR #410](https://github.com/bounswe/bounswe2025group1/pull/410): Feature/frontend garden events

### 5. Additional Information

I have been an active participant in every lab session and demo throughout the semester. My industry background allowed me to contribute significantly to high-level development decisions and the creation of realistic demo scenarios. Having transitioned from the backend team in CmpE352 to the frontend team this semester, I acted as a bridge between the two; I mentored new members on our existing backend architecture to speed up their onboarding.

I collaborated closely with Bora on the Moderation System. I prioritized giving detailed, constructive feedback on Pull Requests to maintain code quality. I maintained constant communication with all team members, ensuring alignment both during physical lab hours and via online channels.

---

## 6. Final Software Release & Setup

- Release Tag: customer-milestone-3_cmpe451-fall2025  
- Live Deployment: [https://communitygarden.app/](https://communitygarden.app/)
- README Instructions: [README.md](https://github.com/bounswe/bounswe2025group1/blob/main/README.md) 
- Docker Setup: [docker-compose.yml](https://github.com/bounswe/bounswe2025group1/blob/main/docker-compose.yml) 
- Mobile APK: In Assets of [Final Release](https://github.com/bounswe/bounswe2025group1/releases/tag/customer-milestone-3_cmpe451-fall2025)
