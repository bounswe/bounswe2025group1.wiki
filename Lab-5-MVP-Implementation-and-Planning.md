# Lab 5: MVP Implementation & Planning

IMPORTANT NOTE: At first the file was created with an invalid name and caused problems. We changed the file name to fix it, so that's why the file appears as new. We did not made any content changes except fixing the file name. The last change made to the original file is in commit "c63f9b271a6f9be8db304bd28c039a213eb24326". Please consider that while assessing the report's version history.

## Objectives

| Objective | Status |
| :--- | :--- |
| A clear, well-defined implementation plan with assigned issues | Done |
| A comprehensive testing and evaluation strategy | In this report |
| Established practices for tracking progress and execution | In this report |
| Current status of your unit test coverage | In this report |
| A sketch/outline of your acceptance test plan | In this report |

## 1. Goals/Objectives for MVP

**What are your MVP goals and objectives?**
*   Reliable task workflow and forum feature with notifications
*   Garden-level real-time communication (Garden Chat)
*   Location & discovery ( Gardens near me)
*   Events ( Workshops within a garden)
*   User Engagement ( Badge system)
*   Moderation Management System

**Why are these the right objectives to focus on at this stage? Also, provide justification.**
These are the right objectives for us to focus on at this stage because they match customer feedback, expectations, and the current direction of the course. Our goals match community, collaboration, and accessibility themes, and they are good fits within the minimum viable functioning product view.
Garden events/workshops were added to the requirements based on the feedback in the customer meeting.
Supporting real-time communication and a possible garden chat were discussed in one of the lectures in which we enacted customer experience.
Similarly, badges for user engagement were also things that we discussed this semester.
In addition, gardens near me, moderation, and notifications were requirements that are not implemented yet, but are critical for MVP.

## 2. Implementation Plan

**Describe your plan for implementing critical functionality**

For the MVP milestone, we have structured our implementation plan by the feedback gathered from the Infrastructure milestone and  the missing or incomplete requirements in the SRS.  We obtained a final objectives about MVP Milestone and their implementation plan.

*   **Notifications:**
    As stated in Requirement 6.1, we will define three primary notification use cases, all of which will be delivered as in-app notifications. To achieve this objective on the backend, the related endpoints must be fully implemented, and integration with Firebase-based push notification mechanisms will be completed. On the frontend, once the notification layouts and interaction patterns are finalized, the implementation will be carried out in full compliance with our accessibility requirements, ensuring that notifications are usable and perceivable for all target users. For the mobile app, in-app notifications will be implemented with the same logic and use cases as the web client.

*   **Garden Chats:**
    As taken as feedback in the Infrastructure milestone, we decided to include garden-level real-time communication (Garden Chat) to improve interaction among garden members. For each garden, an internal chat section will be provided so that only its members can communicate. On the technical side, we plan to use Firebase-based real-time messaging and push notifications to inform users about new chat activity, keeping the implementation consistent with our in-app notifications approach across the system.

*   **Garden Near Me:**
    As taken as feedback in the Infrastructure milestone, we will also focus on the “Garden Near Me” feature to improve garden discoverability. On the backend side, there is no missing component since we already store users’ location data via the Geolocation module. As declared in Requirement 1.7, we will use this data on both web and mobile clients to highlight nearby gardens for users who have provided their location information, making it easier for them to find and join relevant gardens around them.

*   **Garden Events:**
    As taken as feedback in the customer meeting, we decided to add the Garden Events feature to increase engagement and coordination inside each garden. Based on Requirements 8.2.1–8.2.4, garden members will be able to create events with a title, description, date, and time, and set their visibility as private or public. We will implement the necessary backend endpoints and expose event creation and attendance (“Going / Not Going / Maybe”) flows on both web and mobile clients.

*   **Badges:**
    As we declared in the requirements, we will introduce a badge system in this milestone to encourage users to interact more with the platform. For now, we are still in the design phase of defining badge types and the overall badging workflow. Once these decisions are finalized, we will implement the feature following best practices both for backend,frontend and mobile sides.

*   **Moderation:**
    To address the functional requirement 5.3, admins will have their own view as an admin panel. They will be able to see incoming reports about forum posts or comments.  After they inspect the status, they will have the option to either delete that forum post or comment completely, or just to dismiss the report sent.

**Critical Points: Identify the most critical aspects of your MVP and explain how you identified them**

According to the feedback we got in the Infrastructure milestone demo, to make our application useful, the first aspect to focus on is adding Garden-level real-time communication. In case of an emergency in gardens - such as infestations of insects - real-time communication should be a priority. In the feedback  Location & discovery ( Gardens near me) feature was specifically mentioned by the instructor. We will integrate the geolocation of the user to be able to implement it.
Another critical aspect of our MVP is the Badge System, we think that it is essential for increasing user engagement and community participation.

**Issue Tracking: Show your well-defined, assigned issues. How are you tracking them? What tools/practices are you using?**

We are tracking each task with issues, and implementation tasks are exclusively related to PR ‘s with a matching number convention we have decided to use.Issue names have a template such as docs, bugs, requests. They are labeled in terms of milestones they belong in , their urgency etc. For Issue tracking Github Projects is used.
Some examples of well defined issues: Clear summary, linked to requirements, a basic use-case example for clarification, drawbacks, proper labels with relevant development areas, and linked to both milestone plus Project Plan board.

*   [Implement badges](https://github.com/bounswe/bounswe2025group1/issues/359)
*   [Real-time chat feature](https://github.com/bounswe/bounswe2025group1/issues/357)

**Execution Practice: How are you executing your plan? Describe your workflow, development practices, and how team members are coordinating.**

Our team follows an agile workflow using GitHub projects for task tracking and coordination. Each feature is defined as an issue and moves through To Do → In Progress → Done, linked to pull requests for code review. We develop in backend, frontend, and mobile branches following consistent practices like version control and code reviews. Unit tests are applied to verify functionality. Team members communicate primarily through WhatsApp and GitHub comments.

**Progress Tracking: What mechanisms do you have in place to track progress? How do you ensure you're meeting milestones?**

We track progress using GitHub issues, pull requests, and project boards, where each task is assigned, labeled, and reviewed. Weekly lab meetings help us discuss progress, blockers, and next steps toward the MVP milestone. We follow a structured branching model to ensure stable integration and traceable progress. Code reviews are required for every PR to maintain code quality and provide feedback loops. We also communicate through WhatsApp to share updates, coordinate merges, and flag issues quickly. Also, unit and integration tests help measure progress in system reliability and feature completion.

## 3. Lessons Learned & Mitigation

**Reflect on your previous milestone:**

**What was the most important lesson learned from your previous milestone?**
The most important lesson we learned from our previous milestone was the importance of effective teamwork and prioritization. Working as a group taught us how crucial it is to communicate clearly, divide tasks fairly, and set priorities according to deadlines and importance.

**How are you addressing or mitigating issues from previous work?**
We addressed issues from our previous work by analyzing what we did in requirements and what we didn’t, and then making decisions based on that evaluation.

**What changes have you made to your process based on these lessons?**
We improved our process by setting clearer priorities, communicating more effectively, and organizing tasks based on our past analysis.

## 4. Testing Strategy

**Report on the current status of your unit test coverage:**

*   **Quantity:** How many tests do you have? What percentage of your codebase is covered?
*   **Quality:** Are your tests meaningful? Do they catch real issues?

We employ both unit tests and scenario tests to ensure comprehensive coverage of potential issues in our project. While some legacy code remains uncovered, we have consistently added tests for all new features implemented throughout the semester. Currently, over 76% of our  back-end codebase is covered by automated tests. We plan to increase this number to >95% as we get closer to the next milestone. Currently, frontend and backend are not in the same coverage, but this is also something that we are focusing on to improve.
Our testing approach focuses on real-world scenarios, designed to detect issues that may occur in production. In addition to automated unit tests, we also perform manual testing to catch any edge cases that might slip through automation

## 5. Acceptance Test Plan

Provide a sketch/outline of your acceptance test plan. This should focus on business/user acceptance criteria - validating that you are building "the right thing".
Acceptance of an implemented feature should indicate that all required tests, including unit tests and step-by-step feature tests defined in the pull requests, have been successfully completed. From a business perspective, acceptance is confirmed by verifying that the actual behavior aligns with the expected behavior.

*   **Task workflow and forum notifications**
    *   1.1 Pass: Create → assign → assignee receives in-app notification; assignee can accept/decline; assigner receives accept/decline notice.
    *   1.2 Pass: Forum Post → Reply → original poster receives in-app notification.
    *   1.3 Pass: Weather API → Predicted precipitation → users in that location receive an in-app notification.
*   **Garden chat**
    *   Pass: Members can post messages real-time in the garden chats.
*   **Geolocation & discovery**
    *   Pass: Public views show masked location; “Gardens Near Me” returns gardens within a radius.
*   **Events**
    *   Pass: Create a workshop/event within a garden on a specific date; RSVP statuses update.
*   **Badges**
    *   Pass: User receives badges on badge-earnable activities mentioned in [Implement badges](https://github.com/bounswe/bounswe2025group1/issues/359).

**What criteria will you use to determine if your MVP is acceptable from a stakeholder/user perspective?**

After the implementation of the codebase for the next milestone is finished and tested with unit tests and step-by-step replication tests included in PRs, we will do an internal mock demo in which some of the team members will act as end-users or customers. These team members will ask questions considering our requirements for the milestone.

**How will you validate that the MVP meets the intended business goals and user needs?**

The MVP will be considered acceptable if it meets the following criteria:
*   The main user workflows perform smoothly and without usability issues.
*   All milestone-specific features fulfill their intended purpose and deliver tangible value to the user.
*   Feedback from the customer confirms that the MVP addresses the core problem or goal defined in our requirements.

**What scenarios or use cases must the MVP successfully handle to be considered acceptable?**

Firstly, we will create a test document. This test document will include a step-by-step process to test our system based on our scenarios. An example test document is illustrated above. Assigned group members will test our MVP by trying the steps explained in this test document. If all the steps are successful, the MVP will be considered acceptable and ready to be presented.