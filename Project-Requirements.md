# 🌱 Community Garden Planner - Requirements

*Created by: Başak*  
*Date: 26.02.2025*

<details>
  <summary> 1. Introduction</summary>

The **Community Garden Planner** is an online platform where residents collaborate to manage shared gardens by planning tasks, tracking harvests, and sharing gardening experiences.

</details>

<details>
  <summary> 2. Functional Requirements (FR)</summary>

### 2.1 User Management
- **FR1**: The system shall allow users to register and create an account.
- **FR2**: The system shall allow users to log in and log out securely.
- **FR3**: Users shall be able to edit their profile information.

### 2.2 Task Assignments & Tracking
- **FR4**: The system shall allow users to create, assign, and update gardening tasks.
- **FR5**: Users shall be able to track task progress with status updates (e.g., "Pending," "In Progress," "Completed").
- **FR6**: Task notifications shall be sent to assigned users.

### 2.3 Harvest & Maintenance Scheduling
- **FR7**: Users shall be able to log and track harvest data (e.g., plant type, quantity, date).
- **FR8**: The system shall allow users to schedule maintenance tasks.
- **FR9**: Users shall receive maintenance reminders.

### 2.4 Weather-Based Gardening Reminders
- **FR10**: The system shall integrate with a weather API to fetch real-time weather data.
- **FR11**: Users shall receive gardening reminders based on weather conditions.

### 2.5 Community Forum
- **FR12**: Users shall be able to create, edit, and delete discussion posts.
- **FR13**: Users shall be able to comment on forum posts.
- **FR14**: Admins shall have moderation rights.

### 2.6 Notifications
- **FR15**: The system shall send email or in-app notifications for task updates, weather alerts, and forum activity.
- **FR16**: Users shall have the option to enable/disable notifications.

### 2.7 Role-Based Access Control
- **FR17**: The system shall have different roles (Admin, Member, Guest).
- **FR18**: Admins shall be able to manage user permissions.
- **FR19**: **Admin** role capabilities:
  - Full access to create, modify, and delete tasks.
  - Full access to create, edit, or remove forum posts (including other users’ posts).
  - Ability to update all user profiles and manage system-wide settings.
  - Ability to view, edit, and delete any harvest or maintenance schedules.
  - Overall responsibility for moderating community interactions (as per FR14).
- **FR20**: **Member** role capabilities:
  - Can create, assign, and track tasks (FR4, FR5).
  - Can create and comment on forum posts (FR12, FR13).
  - Can edit only their own profile information (FR3).
  - Can log, view, and update harvest/maintenance schedules (FR7, FR8).
  - Receives relevant notifications (FR15, FR16).
- **FR21**: **Guest** role capabilities:
  - Has read-only access to public forum posts and basic garden information.
  - Cannot create or edit tasks; can only view task summaries.
  - Does not have permission to post or comment on the forum.
  - Limited or no access to harvest or maintenance scheduling.
  - Can upgrade to Member via the registration process (FR1).

</details>

<details>
  <summary> 3. Non-Functional Requirements (NFR)</summary>

### 3.1 Performance
- **NFR1**: The system shall handle up to 300 concurrent users.
- **NFR2**: The response time for critical actions (task creation, forum posting) shall not exceed 2 seconds.

### 3.2 Security
- **NFR3**: The system shall enforce HTTPS for secure communication.
- **NFR4**: User authentication shall be implemented using OAuth or JWT.
- **NFR5**: Passwords shall be stored securely using hashing.

### 3.3 Usability
- **NFR6**: The UI shall be mobile-friendly and accessible.
- **NFR7**: Users shall be able to navigate the system with minimal training.

### 3.4 Availability
- **NFR8**: The system shall have an uptime of 99.9%.
- **NFR9**: Data backups shall be performed daily.

### 3.5 Maintainability
- **NFR10**: The system shall follow a modular architecture to facilitate future updates.
- **NFR11**: Code documentation shall be maintained for all major modules.

</details>

---

**Reviewed by:**  Ceylanberk Tola

**Review date:**  26.02.2025


**Reviewed by:**  Eymen Celikturk

**Review date:**  26.02.2025
