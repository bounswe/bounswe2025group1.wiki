
# 🌱 Community Garden Planner-Software Requirements Specification (SRS)
## **Table of Contents**

- [Revision History](#revision-history)
- [Introduction](#introduction)
  - [Purpose](#purpose)
  - [Scope](#scope)
- [Functional Requirements](#functional-requirements)
  - 1 [User Management](#1-user-management)
  - 2 [Task Assignments & Tracking](#2-task-assignments--tracking)
  - 3 [Harvest & Maintenance Scheduling](#3-harvest--maintenance-scheduling)
  - 4 [Weather-Based Gardening Reminders](#4-weather-based-gardening-reminders)
  - 5 [Community Forum](#5-community-forum)
  - 6 [Notifications](#6-notifications)
  - 7 [Role-Based Access Control](#7-role-based-access-control)
    - 7.1 [Platform Management](#71-platform-management)
      - 7.1.2 [System Administrator Role](#712-system-administrator-role)
      - 7.1.3 [Moderator Role](#713-moderator-role)
      - 7.1.4 [Member Role](#714-member-role)
      - 7.1.5 [Guest Role](#715-guest-role)
    - 7.6 [Garden Management](#76-garden-management)
      - 7.6.1 [Manager Role](#761-manager-role)
      - 7.6.2 [Worker Role](#762-worker-role)
- [Non-Functional Requirements](#non-functional-requirements)
  - 1 [Performance](#1-performance)
  - 2 [Security](#2-security)
  - 3 [Usability](#3-usability)
  - 4 [Availability](#4-availability)
  - 5 [Maintainability](#5-maintainability)
- [Appendix](#appendix)

---

---

## Revision History

| Version | Author | Date | Reviewer | Description |
|---------|--------|------|----------|-------------|
| 1.0     | Başak | 26/02/2025 | Ceylanberk, Eymen | Initial Draft |
| 1.1     | Bahadır | 06/03/2025 | Eymen | Elaborated on some requirements and added more|
| 1.2     | İnan | 08/03/2025 | Eymen | Changed the structure of the page |
| 1.3     | Başak | 19/03/2025 | Bahadır | Employ changes from moodle feedback |
| 1.4     | Bahadır | 19/03/2025 | - | Revision After Review: Elaborations and Fixes |

---
## Introduction

### Purpose
The **Community Garden Planner** is an online platform developed to streamline the management of community gardens. Its primary purpose is to provide users with tools to effectively organize gardening tasks, track the progress of completed and pending activities, and maintain detailed logs of garden management. By offering features such as task scheduling, progress tracking, and data logging, the platform aims to simplify garden maintenance and ensure that all tasks are completed efficiently. Additionally, it serves as a centralized repository for garden-related information, making it easy for users to access and update records.
### Scope
The scope of the **Community Garden Planner** extends beyond task management to fostering a vibrant community of garden enthusiasts. It aims to create a social platform where users can connect, share their gardening experiences, seek advice, and collaborate on projects. The platform is designed to support community-building by enabling discussions, sharing tips, and showcasing gardening achievements. By integrating social features such as forums, experience-sharing sections, and advice columns, the Community Garden Planner aspires to transform gardening into a collective and enriching experience for all its users.

## **Functional Requirements**

---

### **1. User Management**

- **1.1**: Users shall be able to register and create an account using email, username, name, surname, password, and optional location information.
- **1.2**: The system shall allow members to log in and log out securely.  
- **1.3**: Members shall be able to edit all their profile information.  
- **1.4**: Members shall be able to upload optional profile pictures.  
- **1.5**: Members shall be able to follow other members.  
- **1.6**: Members shall be able to filter the forum feed to display only posts from members they follow.
- **1.7**: Users shall be able to block other users and report them.
- **1.8**: The system shall recommend nearby gardens for members who provided their location information.  

---

### **2. Task Assignments & Tracking**

- **2.1**: The system shall allow members to create, assign, update, and delete gardening tasks.  
- **2.2**: Garden Members shall be able to track task progress with status updates (e.g., "Pending," "In Progress," "Completed").  
- **2.3**: The system shall offer predefined task categories (e.g., harvest and maintenance) while also allowing users to define and create their own custom task types.
- **2.4**: The system shall have tasks with a title, description, and optional deadline.  
- **2.5**: The system shall allow members to assign multiple assignees to tasks. 
- **2.6**: The system shall support tasks without assignees, allowing members to self-assign on a voluntary basis.  
- **2.7**: Garden members shall be able to accept or decline tasks assigned to them.  
- **2.8**: The system shall send task notifications to assigned users.  

---

### **3. Harvest & Maintenance Scheduling**

- **3.1**: Garden Members shall be able to log and track harvest data (e.g., plant type, quantity, date).  
- **3.2**: The system shall allow garden members to schedule maintenance tasks.  
- **3.3**: The system shall send automated maintenance reminders to users based on scheduled maintenance tasks.
- **3.4**: The system shall support a calendar structure for scheduling tasks and maintenance based on specific dates.  

---

### **4. Weather-Based Gardening Reminders**

- **4.1**: The system shall integrate with a weather API to fetch real-time weather data, using either user-provided location information or the browser’s location services. 
- **4.2**: Users shall receive automated gardening reminders based on weather conditions from API.

---

### **5. Community Forum**

- **5.1**: Members shall be able to create, edit, and delete discussion posts.  
- **5.2**: Members shall be able to comment on forum posts.  
- **5.3**: The system shall provide system administrators and moderators with moderation rights, including the ability to delete inappropriate content.  
- **5.4**: The system shall provide moderators with authorization to delete inappropriate content, manage user reports and alter forum posts.  
- **5.5**: The system shall provide read-only access to public forum posts for guests.  
- **5.6**: Members shall be able to report inappropriate posts to moderators.  
---

### **6. Notifications**

- **6.1**: The system shall in-app notifications for task updates, weather alerts, and forum activity.  
- **6.2**: Users shall have the option to enable or disable specific notifications individually.  
- **6.3**: The system shall **send** notifications for tasks nearing their deadlines.  

---

### **7. Role-Based Access Control**

---

#### **7.1 Platform Management**

- **7.1.1**: The system shall have distinct roles: **System Administrator**, **Moderator**, **Member**, and **Guest**.  

---

##### **7.1.2 System Administrator Role**

- **7.1.2.1**: The system shall have a single or a limited number of **System Administrator(s)** with full control over the platform.  
- **7.1.2.2**: The system shall let **System Administrator(s)** manage every forum post on the platform.  
- **7.1.2.3**: The system shall let **System Administrator(s)** manage any title in any garden.  
- **7.1.2.4**: The system shall let **System Administrator(s)** have the authority to close gardens if abuse of the software is detected.  
- **7.1.2.5**: The system shall let **System Administrator(s)** manage **Moderators** and system-related issues exclusively.  

---

#### **7.1.3 Moderator Role**

- **7.1.3.1**: The system shall support a variable number of **Moderators**.  
- **7.1.3.2**: The system shall let **Moderators** manage forum content, including deleting inappropriate posts and alter posts.  
- **7.1.3.3**: The system shall let **Moderators** receive user reports and take appropriate actions.  
- **7.1.3.4**: The system shall let **Moderators** remove gardens based on user reports or observed violations.  
- **7.1.3.5**: The system shall let **Moderators** ban users who abuse the system.  

---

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

---

#### **7.1.5 Guest Role**

- **7.1.5.1**: The system shall let **Guests** (users without an account) have read-only access to public forum posts.  
- **7.1.5.2**: The system shall let **Guests** have read-only access to basic garden information (garden name, location etc.).  
- **7.1.5.3**: The system shall not let **Guests** create or edit tasks; they may only view task summaries if publicly accessible.  
- **7.1.5.4**: The system shall not let **Guests** post or comment on the forum.  
- **7.1.5.5**: The system shall not let **Guests** view harvest or maintenance scheduling information.  
- **7.1.5.6**: The system shall let **Guests** upgrade to **Member** status via the registration process.  

---

### **7.6 Garden Management**

---

#### **7.6.1 Manager Role**

- **7.6.1.1**: The user who creates a garden shall automatically become the **Manager** of that garden.  
- **7.6.1.2**: The system shall let **Managers** assign tasks to members of the garden.
- **7.6.1.3**: The system shall let **Managers** accept or remove members from their garden.  
- **7.6.1.4**: The system shall let **Managers** appoint other **Members** as additional **Managers** of the garden.  
- **7.6.1.5**: The system shall let **Managers** access to create, modify, and delete tasks.  
- **7.6.1.6**: The system shall let **Managers** view, edit, and delete any harvest or maintenance schedules for their garden. 
- **7.6.1.7**: The system shall let **Managers** create custom task types.  

---

#### **7.6.2 Worker Role**

- **7.6.2.1**: The system shall let **Members** who are accepted into a garden shall become **Workers** in that garden.  
- **7.6.2.2**: The system shall let **Workers** accept or decline tasks assigned by a **Manager**.  
- **7.6.2.3**: The system shall let **Workers** update the status of tasks assigned to them.  
- **7.6.2.4**: The system shall let **Workers** log, view, and update harvest and maintenance schedules for tasks assigned to them.  
- **7.6.2.5**: The system shall let **Workers** post and comment on forum posts within the gardens they belong to.  


## Non-Functional Requirements

### 8. Performance
- **8.1**: The system shall handle up to 300 concurrent users.
- **8.2**:  The system shall have a response time for critical actions (task creation, forum posting) less than 2 seconds.

### 9. Privacy & Security
- **9.1**: The system shall enforce HTTPS for secure communication.
- **9.2**: User authentication shall be implemented using OAuth or JWT.
- **9.3**: Passwords shall be stored securely using hashing.
- **9.4**: Latest available versions of development tools (frameworks, libraries etc.) shall be used.
- **9.5**: _PoLP (Principle of Least Privilage)_ shall be enforced.
- **9.6**: The system shall collect only the minimum data required for functionality.
- **9.7**: Users shall be able to view, export, and delete their personal data.

### 10. Usability
- **10.1**: The UI must be responsive and comply with accessibility standards.
- **10.2**: Users shall be able to navigate the system with minimal training.

### 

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
- **13.9**: The system shall allow text content to be resized up to **200%** without loss of functionality, truncation, or layout issues.  

### 14. Inclusive Design

- **14.1**: The system shall support a broad range of assistive technologies, including but not limited to screen readers, voice control interfaces, and full keyboard-only navigation, to ensure accessibility for users with diverse abilities.  
- **14.2**: The system shall implement **location picker components** for address inputs to enhance user experience and improve accessibility for users with motor or cognitive impairments.  
- **14.3**: The system shall provide configurable **user accessibility preferences**, including options to adjust font size, color contrast, and interface language.  
- **14.4**: The system shall offer multiple **theme options**, including light mode, dark mode, and a high-contrast accessibility mode, allowing users to select a display that best suits their visual needs.  
- **14.5**: The system shall support the inclusion and display of images within garden pages and forum posts to facilitate problem-solving, improve content discoverability, and reduce language barriers.  

### 15. Valuing Contributions and Encouraging Participation

- **15.1**: The system shall implement a recognition mechanism that awards badges, achievements, or “Top Contributor” labels to users based on their activity and engagement within the platform.  
- **15.2**: Badges and achievements should be based on the community contribution of the users. Badges shall be awarded to garden members who complete tasks.
- **15.3**: The system shall support user engagement features such as likes, reactions, and upvotes for forum posts and comments to promote community interaction.  
- **15.4**: The system shall provide a “best answer” selection feature for forum questions to highlight high-quality contributions.  
- **15.5**: The system shall deliver in-app notifications to users when their contributions receive engagement (e.g., likes, replies, upvotes) or when activity-based milestones are achieved.  
- **15.6**: The system shall display personalized feedback indicating the impact of a user’s contributions on garden progress (e.g., “Your completed tasks are x% of all tasks.”).  
- **15.7**: The system shall include impact summaries on garden pages that visualize cumulative contributions to encourage ongoing participation.  



### 16. Internationalization and Localization
- **16.1**: The system shall use a translation framework (e.g., react-i18next) to separate UI text from code and store it in language resource files.
- **16.2**: The system shall avoid hardcoded text in components; instead, all UI text shall reference translation keys.
- **16.3**: The system shall support both left-to-right (LTR) and right-to-left (RTL) script layouts.
- **16.4**: The system shall correctly mirror UI layouts for RTL languages such as Arabic or Hebrew.
- **16.5**: The system shall use internationalization APIs (e.g., Intl.DateTimeFormat, Intl.NumberFormat) to display dates, times, numbers, and measurement units according to the user’s locale.
- **16.6**: The system shall store dates and times in a standardized format (e.g., ISO 8601) and convert them to locale-specific formats for display.
- **16.7**: The system shall include a lang attribute in the root HTML element and dynamically update it based on the selected language.
- **16.8**: The system shall use the language of the user's environment as default. The system shall also let users change language based on their preferences.
    
## Appendix
- **A.** [Glossary](https://github.com/bounswe/bounswe2025group1/wiki/Glossary) 

---




