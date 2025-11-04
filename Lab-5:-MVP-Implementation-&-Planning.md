# Lab 5: MVP Implementation & Planning  

## Objectives  

| Objective | Status |
|------------|---------|
| A clear, well-defined implementation plan with assigned issues | ✅ Done |
| A comprehensive testing and evaluation strategy | 📘 In this report |
| Established practices for tracking progress and execution | 📘 In this report |
| Current status of your unit test coverage | 📘 In this report |
| A sketch/outline of your acceptance test plan | 📘 In this report |


---

## 1. Goals/Objectives for MVP  

### MVP Objectives  
- Reliable task workflow and forum feature with notifications  
- Garden-level real-time communication (Garden Chat)  
- Location & discovery (Gardens Near Me)  
- Events (Workshops within a garden)  
- User Engagement (Badge system)  
- Moderation Management System  

### Justification  
These are the right objectives for us to focus on at this stage because they align with **customer feedback**, **expectations**, and the **current direction of the course**.  
Our goals match the **community**, **collaboration**, and **accessibility** themes and are well-suited to the **minimum viable product (MVP)** vision.  

- **Garden events/workshops** were added based on customer meeting feedback.  
- **Garden chat / real-time communication** was discussed in lectures simulating customer experience.  
- **Badges for engagement** were also covered this semester as a user motivation element.  
- **Gardens Near Me**, **moderation**, and **notifications** are still unimplemented but essential for MVP completeness.  

---

## 2. Implementation Plan  

### Overview  
For the MVP milestone, our implementation plan builds on feedback from the **Infrastructure milestone** and **unmet requirements** in the SRS.  
We finalized our MVP objectives and created a structured plan to implement them efficiently.

---

### Notifications  
As defined in **Requirement 6.1**, three primary notification use cases will be implemented as **in-app notifications**.  

**Backend:**  
- Complete related endpoints.  
- Integrate Firebase-based push notification mechanism.  

**Frontend:**  
- Finalize notification layouts and interactions with accessibility compliance.  
- Implement consistent notification logic across web and mobile clients.  

---

### Garden Chats  
Based on Infrastructure milestone feedback, we are adding **garden-level real-time communication** to improve interaction among members.  

**Implementation:**  
- Firebase-based real-time messaging and push notifications.  
- Each garden will have a private internal chat.  
- Consistent with notification logic across the system.  

---

### Gardens Near Me  
To enhance garden discoverability, we are implementing **location-based discovery**.  

**Backend:**  
- Uses existing Geolocation module (Requirement 1.7).  

**Frontend/Mobile:**  
- Highlights nearby gardens for users who provide location access.  

---

### Garden Events  
Added following the **customer meeting** to improve coordination.  

**Based on Requirements 8.2.1–8.2.4:**  
- Members can create events (title, description, date, time).  
- Visibility options: private or public.  
- Backend endpoints + event creation/RSVP flow on all clients.  

---

### Badges  
Introduced to **encourage user engagement** and interaction.  

**Current status:**  
- Design phase (badge types, earning conditions).  
- Implementation to follow finalized definitions for backend, frontend, and mobile.  

---

### Moderation  
To satisfy **Functional Requirement 5.3**, we will implement an **Admin Panel**.  

**Admin Capabilities:**  
- View reports on forum posts/comments.  
- Delete or dismiss reported content.  

---

### Critical Points  
From Infrastructure milestone feedback, our **highest priorities** are:  
- **Real-time communication (Garden Chat)** — essential for emergencies (e.g., infestations).  
- **Location & Discovery** — requested explicitly by the instructor.  
- **Badge System** — critical for engagement and participation.  

---

### Issue Tracking  
We use **GitHub Projects** for structured issue tracking.  
Each task is linked to a PR using a consistent naming convention and labels (docs, bugs, requests, etc.).  

**Example Issues:**  
- [Implement badges](https://github.com/bounswe/bounswe2025group1/issues/359)  
- [Real-time chat feature](https://github.com/bounswe/bounswe2025group1/issues/357)  

**Issue Attributes:**  
- Clear summary  
- Linked requirements  
- Example use case  
- Drawbacks and urgency labels  
- Proper milestone linkage  

---

### Execution Practice  
We follow an **agile workflow** using **GitHub Projects** for coordination:  

- Each feature → issue → linked to PR.  
- Branch model: backend / frontend / mobile.  
- Unit tests on all new code.  
- Communication: WhatsApp + GitHub comments.  
- Regular reviews for quality assurance.  

---

### Progress Tracking  
We track progress using:  
- GitHub issues, PRs, and project boards  
- Weekly lab meetings to discuss blockers and next steps  
- Structured branching and mandatory code reviews  
- WhatsApp coordination for fast updates  
- Unit and integration tests for feature completion metrics  

---

## 3. Lessons Learned & Mitigation  

### Key Lesson  
The most important lesson from the previous milestone was the **importance of effective teamwork and prioritization**.  

### Mitigation Actions  
- Analyzed missed vs. completed requirements.  
- Reorganized priorities accordingly.  

### Process Improvements  
- Clearer priority-setting  
- Better communication  
- Task organization based on retrospective analysis  

---

## 4. Testing Strategy  

### Coverage  
- **>75%** of codebase covered by automated tests  
- Target: **>95%** by next milestone  

### Approach  
- Unit tests + scenario-based tests  
- Tests focus on **real-world issues**  
- Manual testing complements automation for edge cases  

### Quality  
- Tests are designed to identify realistic functional issues  
- Legacy code coverage is gradually increasing  

---

## 5. Acceptance Test Plan  

### Acceptance Criteria  
Acceptance of an implemented feature requires that all:  
- Unit tests and step-by-step feature tests (in PRs) are complete  
- Actual behavior matches expected business behavior  

---

### Feature Test Outline  

#### Task Workflow & Forum Notifications  
| Step | Expected Result |
|------|-----------------|
| 1.1 | Create → Assign → Assignee receives in-app notification; can accept/decline; assigner notified |
| 1.2 | Forum Post → Reply → Original poster receives in-app notification |
| 1.3 | Weather API → Predicted precipitation → Users in affected area receive notification |

#### Garden Chat  
- Members can post and receive messages **in real-time** in Garden Chats.  

#### Geolocation & Discovery  
- Public views mask exact location.  
- “Gardens Near Me” lists gardens within a certain radius.  

#### Events  
- Members can create workshops/events with a set date/time.  
- RSVP statuses update dynamically.  

#### Badges  
- Users receive badges for eligible activities (see [#359](https://github.com/bounswe/bounswe2025group1/issues/359)).  

---

### MVP Acceptance Criteria  

**The MVP will be acceptable if:**  
- Main user workflows function smoothly and meet usability standards.  
- Milestone-specific features deliver tangible user value.  
- Customer feedback confirms alignment with requirements.  

**Validation Approach:**  
- Internal **mock demo** simulating end-user behavior.  
- Team members act as testers, following defined test scenarios.  

**Test Process:**  
- A shared test document defines step-by-step user actions.  
- MVP passes when all defined steps succeed without issues.  

---

