# 🌱 Community Garden Planner - Requirements

*Created by: Başak*  
*Date: 26.02.2025*

Check out the [glossary](https://github.com/bounswe/bounswe2025group1/wiki/Glossary) for the terms used in the listed requirements.

<details>
  <summary> 1. Introduction</summary>

The **Community Garden Planner** is an online platform where residents collaborate to manage shared gardens by planning tasks, tracking harvests, and sharing gardening experiences.

</details>

<details>
  <summary> 2. Functional Requirements </summary>

### 2.1 User Management
- **2.1.1**: The system shall allow users to register and create an account.
- **2.1.2**: The system shall allow users to log in and log out securely.
- **2.1.3**: Users shall be able to edit their profile information.

### 2.2 _Task_ Assignments & Tracking
- **2.2.1**: The system shall allow users to create, assign, and update gardening tasks.
- **2.2.2**: Users shall be able to track task progress with status updates (e.g., "Pending," "In Progress," "Completed").
- **2.2.3**: Task _notifications_ shall be sent to assigned users.

### 2.3 Harvest & _Maintenance Scheduling_
- **2.3.1**: Users shall be able to log and track _harvest data_ (e.g., plant type, quantity, date).
- **2.3.2**: The system shall allow users to schedule maintenance tasks.
- **2.3.3**: Users shall receive maintenance reminders.

### 2.4 Weather-Based Gardening Reminders
- **2.4.1**: The system shall integrate with a _weather API_ to fetch real-time weather data.
- **2.4.2**: Users shall receive gardening reminders based on weather conditions.

### 2.5 Community Forum
- **2.5.1**: Users shall be able to create, edit, and delete discussion posts.
- **2.5.2**: Users shall be able to comment on _forum_ posts.
- **2.5.3**: _Admins_ shall have _moderation_ rights.

### 2.6 Notifications
- **2.6.1**: The system shall send email or in-app notifications for task updates, weather alerts, and forum activity.
- **2.6.2**: Users shall have the option to enable/disable specific notifications individually.

### 2.7 Role-Based Access Control
- **2.7.1**: The system shall have different roles (Admin, Member, Guest).
- **2.7.2**: Admins shall be able to manage user permissions.
- **2.7.3**: **Admin** role capabilities:
  - Full access to create, modify, and delete tasks.
  - Full access to create, edit, or remove forum posts (including other users’ posts).
  - Ability to update all user profiles and manage system-wide settings.
  - Ability to view, edit, and delete any harvest or maintenance schedules.
  - Overall responsibility for moderating community interactions (as per 2.5.3).
- **2.7.4**: _**Member**_ role capabilities:
  - Can create, assign, and track tasks (2.2.1, 2.2.2).
  - Can create and comment on forum posts (2.5.1, 2.5.2).
  - Can edit only their own profile information (2.1.3).
  - Can log, view, and update harvest/maintenance schedules (2.3.1, 2.3.2).
  - Receives relevant notifications (2.6.1, 2.6.2).
- **2.7.5**: _**Guest**_ role capabilities:
  - Has read-only access to public forum posts and basic garden information.
  - Cannot create or edit tasks; can only view task summaries.
  - Does not have permission to post or comment on the forum.
  - Limited or no access to harvest or maintenance scheduling.
  - Can upgrade to Member via the registration process (2.1.1).

</details>

<details>
  <summary> 3. Non-Functional Requirements </summary>

### 3.1 Performance
- **3.1.1**: The system shall handle up to 300 concurrent users.
- **3.1.2**: The response time for critical actions (task creation, forum posting) shall not exceed 2 seconds.

### 3.2 Security
- **3.2.1**: The system shall enforce HTTPS for secure communication.
- **3.2.2**: User authentication shall be implemented using OAuth or JWT.
- **3.2.3**: Passwords shall be stored securely using hashing.
- **3.2.4**: Latest available versions of development tools (frameworks, libraries etc.) shall be used.
- **3.2.5**: _PoLP (Principle of Least Privilage)_ shall be enforced.

### 3.3 Usability
- **3.3.1**: The UI shall be mobile-friendly and accessible.
- **3.3.2**: Users shall be able to navigate the system with minimal training.

### 3.4 Availability
- **3.4.1**: The system shall have an uptime of 99.9%.
- **3.4.2**: Data backups shall be performed daily.
- **3.4.3**: The system shall provide a _mobile application_ that supports _offline functionality_.
- **3.4.4**: The system shall allow _data synchronization_ for offline access.
- **3.4.5**: The system shall provide access to previously synchronized data in offline access.
- **3.4.6**: The system shall allow users to input and store data offline via _local data storage_.
- **3.4.7**: The system shall queue offline data entries as _pending sync_ for future synchronization.
- **3.4.8**: The system shall _automatically synchronize_ offline data entries when internet access is restored.
- **3.4.9**: The system shall process synchronized data and provide updated information to the user.
- **3.4.10**: The system shall _refresh offline data_ during synchronization for future access.

### 3.5 Maintainability
- **3.5.1**: The system shall follow a modular architecture to facilitate future updates.
- **3.5.2**: Code documentation shall be maintained for all major modules.

</details>



---

**Reviewed by:**  Ceylanberk Tola

**Review date:**  26.02.2025


**Reviewed by:**  Eymen Celikturk

**Review date:**  26.02.2025


**Reviewed by:**  Bahadır Kuşcan

**Review date:**  04.03.2025
