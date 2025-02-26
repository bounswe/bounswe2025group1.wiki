# 🌱 Community Garden Planner - Requirements

Created by: Başak    
Date: 26.02.2025

## 1. Introduction
The **Community Garden Planner** is an online platform where residents collaborate to manage shared gardens by planning tasks, tracking harvests, and sharing gardening experiences.

## 2. Functional Requirements (FR)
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

## 3. Non-Functional Requirements (NFR)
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

---
Reviewed by:   
Review date: 

Reviewed by:    
Review date: 
