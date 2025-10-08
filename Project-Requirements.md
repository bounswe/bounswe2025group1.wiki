# 🌱 Community Garden Planner-Software Requirements Specification (SRS)

## Table of Contents

- [🌱 Community Garden Planner-Software Requirements Specification (SRS)](#-community-garden-planner-software-requirements-specification-srs)
  - [Table of Contents](#table-of-contents)
  - [Revision History](#revision-history)
  - [Introduction](#introduction)
    - [Purpose](#purpose)
    - [Scope](#scope)
  - [Functional Requirements](#functional-requirements)
    - [1. User Management](#1-user-management)
    - [2. Task Assignments \& Tracking](#2-task-assignments--tracking)
    - [3. Harvest \& Maintenance Scheduling](#3-harvest--maintenance-scheduling)
    - [4. Weather-Based Gardening Reminders](#4-weather-based-gardening-reminders)
    - [5. Community Forum](#5-community-forum)
    - [6. Notifications](#6-notifications)
    - [7. Role-Based Access Control](#7-role-based-access-control)
      - [7.1 Platform Management](#71-platform-management)
        - [7.1.2 System Administrator Role](#712-system-administrator-role)
      - [7.1.3 Moderator Role](#713-moderator-role)
      - [7.1.4 Member Role](#714-member-role)
      - [7.1.5 Guest Role](#715-guest-role)
      - [7.2 Garden Management](#72-garden-management)
      - [7.2.1 Manager Role](#721-manager-role)
      - [7.2.2 Worker Role](#722-worker-role)
    - [8. Garden Features](#8garden-features)
      - [8.1 Garden Chat](#81-garden-chat)
      - [8.2 Garden Events](#82-garden-events)
  - [Non-Functional Requirements](#non-functional-requirements)
    - [9. Performance](#9-performance)
    - [10. Usability](#10-usability)
    - [11. Availability](#11-availability)
    - [12. Maintainability](#12-maintainability)
    - [13. Accessibility and WCAG 2.1 AA Compliance](#13-accessibility-and-wcag-21-aa-compliance)
    - [14. Inclusive Design](#14-inclusive-design)
    - [15. Valuing Contributions and Encouraging Participation](#15-valuing-contributions-and-encouraging-participation)
  - 16 [Internationalization and Localization](#16-internationalization-and-localization)
    - 16.1 [Language and Translation](#161-language-and-translation)
    - 16.2 [Right-to-Left (RTL) Support](#162-right-to-left-rtl-support)
    - 16.3 [Locale-Aware Formatting](#163-locale-aware-formatting)
    - 16.4 [Multilingual Accessibility](#164-multilingual-accessibility)
  - 17 [Ethics & Data Protection](#17-ethics--data-protection)
    - 17.1 [Privacy by Design](#171-privacy-by-design)
    - 17.2 [Transparency & Accountability](#172-transparency--accountability)
    - 17.3 [Fairness & Non-Discrimination](#173-fairness--non-discrimination)
    - 17.4 [Security & Protection](#174-security--protection)
  - [Appendix](#appendix)

## Revision History

| Version | Author | Date | Reviewer | Description |
|---------|--------|------|----------|-------------|
| 1.0     | Başak | 26/02/2025 | Ceylanberk, Eymen | Initial Draft |
| 1.1     | Bahadır | 06/03/2025 | Eymen | Elaborated on some requirements and added more|
| 1.2     | İnan | 08/03/2025 | Eymen | Changed the structure of the page |
| 1.3     | Başak | 19/03/2025 | Bahadır | Employ changes from moodle feedback |
| 1.4     | Bahadır | 19/03/2025 | - | Revision After Review: Elaborations and Fixes |
| 1.5     | Tolga | 08/10/2025 | - | Collaborative updates to requirements of 451 |

## Introduction

### Purpose

The **Community Garden Planner** is an online platform developed to streamline the management of community gardens. Its primary purpose is to provide users with tools to effectively organize gardening tasks, track the progress of completed and pending activities, and maintain detailed logs of garden management. By offering features such as task scheduling, progress tracking, and data logging, the platform aims to simplify garden maintenance and ensure that all tasks are completed efficiently. Additionally, it serves as a centralized repository for garden-related information, making it easy for users to access and update records.

### Scope

The scope of the **Community Garden Planner** extends beyond task management to fostering a vibrant community of garden enthusiasts. It aims to create a social platform where users can connect, share their gardening experiences, seek advice, and collaborate on projects. The platform is designed to support community-building by enabling discussions, sharing tips, and showcasing gardening achievements. By integrating social features such as forums, experience-sharing sections, and advice columns, the Community Garden Planner aspires to transform gardening into a collective and enriching experience for all its users.

## **Functional Requirements**

### **1. User Management**

- **1.1**: Users shall be able to register and create an account using email, username, name, surname, password, and optional location information.
- **1.2**: The system shall allow users to log in and log out securely.
- **1.3**: Users shall be able to edit all their profile information.
- **1.4**: Users shall be able to upload optional profile pictures.
- **1.5**: Users shall be able to follow other users.
- **1.6**: Users shall be able to filter the forum feed to display only posts from users they follow.
- **1.7**: The system shall recommend nearby gardens for users who provided their location information.

### **2. Task Assignments & Tracking**

- **2.1**: The system shall allow users to create, assign, update, and delete gardening tasks.  
- **2.2**: Users shall be able to track task progress with status updates (e.g., "Pending," "In Progress," "Completed").  
- **2.3**: The system shall provide a set of predefined task types (system-defined): harvest and maintanence schedules, and users shall have the option to create custom (user-defined) task types.
- **2.4**: The system shall have tasks with a title, description, and optional deadline.  
- **2.5**: The system shall allow users to assign multiple assignees to tasks.
- **2.6**: The system shall support tasks without assignees, allowing users to self-assign on a voluntary basis.  
- **2.7**: Users shall be able to accept or decline tasks assigned to them.  
- **2.8**: The system shall send task notifications to assigned users.  
- **2.9**: The system shall send notifications to task assigners about acceptance or decline of the task.

### **3. Harvest & Maintenance Scheduling**

- **3.1**: Users shall be able to log and track harvest data (e.g., plant type, quantity, date).  
- **3.2**: The system shall allow users to schedule maintenance tasks.  
- **3.3**: The system shall send automated maintenance reminders to users based on scheduled maintenance tasks.
- **3.4**: The system shall support a calendar structure for scheduling tasks and maintenance based on specific dates.  

### **4. Weather-Based Gardening Reminders**

- **4.1**: The system shall integrate with a weather API to fetch real-time weather data.  
- **4.2**: Users shall receive automated gardening reminders based on weather conditions from API.

### **5. Community Forum**

- **5.1**: Users shall be able to create, edit, and delete discussion posts.  
- **5.2**: Users shall be able to comment on forum posts.  
- **5.3**: The system shall provide system administrators and moderators with moderation rights, including the ability to delete inappropriate content.  
- **5.4**: The system shall provide moderators with authorization to delete inappropriate content, manage user reports and alter forum posts.  
- **5.5**: The system shall provide read-only access to public forum posts for guests.  
- **5.6**: Members shall be able to report inappropriate posts and users to moderators.  
- **5.6**: The system shall provide garden-spesific communication spaces to facilitate communication and coordination within a garden.

### **6. Notifications**

- **6.1**: The system shall in-app notifications for task updates, weather alerts, and forum activity.  
- **6.2**: Users shall have the option to enable or disable specific notifications individually.  
- **6.3**: The system shall **send** notifications for tasks nearing their deadlines.  

### **7. Role-Based Access Control**

#### **7.1 Platform Management**

- **7.1.1**: The system shall have distinct roles: **System Administrator**, **Moderator**, **Member**, and **Guest**.  

##### **7.1.2 System Administrator Role**

- **7.1.2.1**: The system shall have a single or a limited number of **System Administrator(s)** with full control over the platform.  
- **7.1.2.2**: The system shall let **System Administrator(s)** manage every forum post on the platform.  
- **7.1.2.3**: The system shall let **System Administrator(s)** manage any title in any garden.  
- **7.1.2.4**: The system shall let **System Administrator(s)** have the authority to close gardens if abuse of the software is detected.  
- **7.1.2.5**: The system shall let **System Administrator(s)** manage **Moderators** and system-related issues exclusively.  

#### **7.1.3 Moderator Role**

- **7.1.3.1**: The system shall support a variable number of **Moderators**.  
- **7.1.3.2**: The system shall let **Moderators** manage forum content, including deleting inappropriate posts and alter posts.  
- **7.1.3.3**: The system shall let **Moderators** receive user reports and take appropriate actions.  
- **7.1.3.4**: The system shall let **Moderators** remove gardens based on user reports or observed violations.  
- **7.1.3.5**: The system shall let **Moderators** ban users who abuse the system.  

#### **7.1.4 Member Role**

- **7.1.4.1**: Users who register to the platform shall automatically become **Members**.  
- **7.1.4.2**: The system shall let **Members** request to join a garden.  
- **7.1.4.3**: The system shall let **Members** leave a garden.  
- **7.1.4.4**: The system shall let **Members** create a garden.  
- **7.1.4.5**: The system shall let **Members** create, assign, and track tasks within the gardens they manage.  
- **7.1.4.6**: The system shall let **Members** create and comment on forum posts.  
- **7.1.4.7**: The system shall let **Members** edit only their own profile information.  
- **7.1.4.8**: The system shall let **Members** log, view, and update harvest and maintenance schedules within the gardens they belong to.  
- **7.1.4.9**: The system shall let **Members** receive relevant notifications about tasks, posts, and garden activities.  
- **7.1.4.10**: The system shall let **Members** accept or decline tasks assigned to them.  

#### **7.1.5 Guest Role**

- **7.1.5.1**: The system shall let **Guests** (users without an account) have read-only access to public forum posts.  
- **7.1.5.2**: The system shall let **Guests** have read-only access to basic garden information (garden name, location etc.).  
- **7.1.5.3**: The system shall not let **Guests** create or edit tasks; they may only view task summaries if publicly accessible.  
- **7.1.5.4**: The system shall not let **Guests** post or comment on the forum.  
- **7.1.5.5**: The system shall not let **Guests** view harvest or maintenance scheduling information.  
- **7.1.5.6**: The system shall let **Guests** upgrade to **Member** status via the registration process.  

#### **7.2 Garden Management**

#### **7.2.1 Manager Role**

- **7.2.1.1**: The user who creates a garden shall automatically become the **Manager** of that garden.  
- **7.2.1.2**: The system shall let **Managers** assign tasks to members of the garden.
- **7.2.1.3**: The system shall let **Managers** accept or remove members from their garden.  
- **7.2.1.4**: The system shall let **Managers** appoint other **Members** as additional **Managers** of the garden.  
- **7.2.1.5**: The system shall let **Managers** access to create, modify, and delete tasks.  
- **7.2.1.6**: The system shall let **Managers** view, edit, and delete any harvest or maintenance schedules for their garden.
- **7.2.1.7**: The system shall let **Managers** create custom task types.  
- **7.2.1.8**: The system shall allow Managers to edit or delete any event within their garden. Event Managers shall be able to edit or delete only the events they created.

#### **7.2.2 Worker Role**

- **7.2.2.1**: The system shall let **Members** who are accepted into a garden shall become **Workers** in that garden.  
- **7.2.2.2**: The system shall let **Workers** accept or decline tasks assigned by a **Manager**.  
- **7.2.2.3**: The system shall let **Workers** update the status of tasks assigned to them.  
- **7.2.2.4**: The system shall let **Workers** log, view, and update harvest and maintenance schedules for tasks assigned to them.  
- **7.2.2.5**: The system shall let **Workers** post and comment on forum posts within the gardens they belong to.

### **8.Garden Features**

#### **8.1. Garden Chat**

- **8.1.1**: The system shall provide a chat section within each garden to support internal communication only among its members.
- **8.1.2**: The system shall allow Managers to configure chat permissions (e.g., “Manager-only messages” or “All members can write”).
- **8.1.3**: The system shall display messages in chronological order, including the sender’s name and time.

#### **8.2 Garden Events**

- **8.2.1**: The system shall allow garden members to create events within the gardens they belong to.
- **8.2.2**: The system shall allow event creators to define the event title, description, date, and time.
- **8.2.3**: The system shall allow event creators to set the visibility level of each event as either Private (visible only to garden members) or Public (visible to all platform users).
- **8.2.4**: The system shall allow users to vote on their attendance decision (e.g., “Going,” “Not Going,” “Maybe”).

## Non-Functional Requirements

### 9. Performance

- **9.1**: The system shall handle up to 300 concurrent users.
- **9.2**:  The system shall have a response time for critical actions (task creation, forum posting) less than 2 seconds.

### 10. Usability

- **10.1**: The UI must be responsive and comply with accessibility standards.
- **10.2**: Users shall be able to navigate the system with minimal training.

### 11. Availability

- **11.1**: The system shall have an uptime of 99.9%.
- **11.2**: Data backups shall be performed daily.
- **11.3**: The system shall process synchronized data and provide updated information to the user.

### 12. Maintainability

- **12.1**: The system shall follow a modular architecture to facilitate future updates.
- **12.2**: Code documentation shall be maintained for all major modules.

### 13. Accessibility and WCAG 2.1 AA Compliance

- **13.1**: The system shall provide descriptive text alternatives for all non-text content (e.g., images, icons, buttons) to ensure compatibility with assistive technologies such as screen readers.  
- **13.2**: The system shall utilize ARIA attributes (`aria-label`, `aria-describedby`, `aria-labelledby`) where standard HTML semantics are insufficient to provide meaningful descriptions of interactive components.  
- **13.3**: The system shall ensure a minimum color contrast ratio of **4.5:1** for standard text and **3:1** for large text and graphical elements, in accordance with WCAG 2.1 AA guidelines. [[Source]](https://webaim.org/resources/contrastchecker/)
- **13.4**: The system shall provide an optional **high-contrast mode** that can be toggled by the user to improve visibility for users with visual impairments.  
- **13.5**: The system shall support complete keyboard navigation for all interactive elements, including task management, forum interactions, and profile actions, using standard keyboard keys (`Tab`, `Shift+Tab`, `Enter`, `Space`).  
- **13.6**: The system shall use semantic HTML elements (e.g., `<main>`, `<nav>`, `<header>`, `<section>`, `<button>`) to enhance compatibility with assistive technologies and improve document structure.  
- **13.7**: The system shall undergo accessibility testing using major screen readers (e.g., NVDA, VoiceOver) to verify accurate reading order, label associations, and element roles.  
- **13.8**: The system shall ensure that all user interface components are responsive and adaptable to a variety of screen sizes and device orientations.  
- **13.9**: The system shall allow text content and images to be resized up to **200%** without loss of functionality, truncation, or layout issues.  

### 14. Inclusive Design

- **14.1**: The system shall support a broad range of assistive technologies, including but not limited to screen readers, voice control interfaces, and full keyboard-only navigation, to ensure accessibility for users with diverse abilities.  
- **14.2**: The system shall implement **location picker components** for address inputs to enhance user experience and improve accessibility for users with motor or cognitive impairments.  
- **14.3**: The system shall provide configurable **user accessibility preferences**, including options to adjust font size, color contrast, and interface language.  
- **14.4**: The system shall offer multiple **theme options** (light mode, dark mode, and a high-contrast accessibility mode), allowing users to select a display that best suits their visual needs.  
- **14.5**: The system shall support the inclusion and display of images within garden pages and forum posts to facilitate problem-solving, improve content discoverability, and reduce language barriers.  

- **14.6**: The system shall support display of images with different resolutions to accomodate for different data accesibility and possible connection problems.  

### 15. Valuing Contributions and Encouraging Participation

- **15.1**: The system shall implement a recognition mechanism that awards badges, achievements, or “Top Contributor” labels to users based on their activity, attended events and engagement within the platform.  
- **15.2**: The system shall support user engagement features such as likes, reactions, and upvotes for forum posts and comments to promote community interaction.  
- **15.3**: The system shall provide a “best answer” selection feature for forum questions to highlight high-quality contributions.  
- **15.4**: The system shall deliver in-app notifications to users when their contributions receive engagement (e.g., likes, replies, upvotes) or when activity-based milestones are achieved.  
- **15.5**: The system shall display personalized feedback indicating the impact of a user’s contributions on garden progress (e.g., “Your completed task increased the harvest yield by 20%”).  
- **15.6**: The system shall include impact summaries on user profile pages that visualize cumulative contributions and achievements to encourage ongoing participation.  

### 16. Internationalization and Localization

#### **16.1 Language and Translation**

- 16.1.1: The system shall use a translation framework (e.g., react-i18next) to separate UI text from code and store it in language resource files.
- 16.1.2: The system shall avoid hardcoded text in components; instead, all UI text shall reference translation keys.

#### **16.2 Right-to-Left (RTL) Support**

- 16.2.1: The system shall support both left-to-right (LTR) and right-to-left (RTL) script layouts.
- 16.2.2: The system shall correctly mirror UI layouts for RTL languages such as Arabic or Hebrew.

#### **16.3 Locale-Aware Formatting**

- 16.3.1: The system shall use internationalization APIs (e.g., Intl.DateTimeFormat, Intl.NumberFormat) to display dates, times, numbers, and measurement units according to the user’s locale.
- 16.3.2: The system shall store dates and times in a standardized format (e.g., ISO 8601) and convert them to locale-specific formats for display.

#### **16.4 Multilingual Accessibility**

- 16.4.1: The system shall include a lang attribute in the root HTML element and dynamically update it based on the selected language.

### 17. Ethics & Data Protection

#### **17.1 Privacy by Design**

- 17.1.1: The system shall collect only the minimum personal data necessary for functionality (e.g., username, email, location if provided voluntarily).
- 17.1.2: The system shall apply anonymization or pseudonymization techniques to protect personally identifiable information (PII) wherever feasible (e.g., analytics, reporting).
- 17.1.3: The system shall obtain explicit user consent before collecting or processing personal data.
- 17.1.4: The system shall allow users to view, download, and delete their data in compliance with privacy regulations such as the GDPR and CCPA.
- 17.1.5: The system shall clearly communicate how user data is collected, used, and shared through a transparent Privacy Policy.
- 17.1.6: The system shall provide user-controlled privacy settings (e.g., controlling profile visibility, data sharing preferences).
- 17.1.7: The system shall employ masking the exact location of a garden and only support neighboring information in order to avoid exposing a user's exactlocation.

#### **17.2 Transparency & Accountability**

- 17.2.1: The system shall make data flows and system decisions transparent and explainable to users.
- 17.2.2: The system shall maintain logs of all significant automated actions to ensure auditability.
- 17.2.3: The system shall document the assumptions, limitations, and potential biases of algorithms used.

#### **17.3 Fairness & Non-Discrimination**

- 17.3.1: The system shall be designed and tested to avoid reinforcing social, cultural, or demographic biases in datasets or user interactions.
- 17.3.2: The system shall ensure equitable access and experience for users across diverse demographics, languages, and abilities.
- 17.3.3: The system shall be periodically audited for fairness and unintended harms.
- 17.3.4: All public contributions and user recognition features (e.g., badges, achievements) shall be awarded based on transparent, merit-based criteria.

#### **17.4 Security & Protection**

- 17.4.1: All communication shall be encrypted via HTTPS/TLS.
- 17.4.2: Confidential data (e.g. passwords) shall not be stored as plain-text, strong encryption/hashing algorithms shall be used (e.g. SHA-256).
- 17.4.2: The system shall implement multi-layered access control, ensuring that users can access only the data necessary for their role.
- 17.4.3: The system shall enforce strong authentication mechanisms (e.g., multi-factor authentication).
- 17.4.4: The system shall delete location data upon the user's request.
- 17.4.5: Regular security audits and penetration tests shall be conducted to assess and enhance the robustness of the platform’s security posture.
- 17.4.6: Latest available versions of development tools (frameworks, libraries etc.) shall be used.
- 17.4.7: _PoLP (Principle of Least Privilege)_ shall be enforced.

## Appendix

- **A.** [Glossary](https://github.com/bounswe/bounswe2025group1/wiki/Glossary)
