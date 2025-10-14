## Scenario: Garden Creation, Gardening Tasks, and Garden Interactions

---

## User Persona

- **Mestan Arabacı (58)** is a retired school teacher and gardening enthusiast from Eskişehir, Yenikent. She decided to use her retirement pension to buy a hobby garden. However, she does not feel she can do enough for the garden, and she thinks she could use some help and some company in the garden. Therefore, she decided to use the Community Garden Planner app to find new people to join her in garden tasks.
---

## Pre-Conditions

- Mestan is a registered **Member** of the platform.
- Mestan is logged in. 
---

## Scenario Steps

1. Mestan logs into the **Community Garden Planner** platform.
2. She navigates to the **Gardens** section and clicks **Add Garden**.
3. She enters her garden information (name, description, location) and uploads a picture.
4. She navigates to the **Forum** section and creates a post about her new garden.
5. After a while, a few people see the post about the garden and join.
6. Then, she decides to create a watering task for one of the workers.

---
## Post-Conditions

- Mestan’s new garden has been created and is visible in the Gardens section.
- The forum post about her garden is visible.
- New members who saw the post have joined the garden and appear under Garden Members.
- Mestan has created a watering task and assigned it to a worker, which is now listed under the garden’s Tasks tab.
- System reflects correct ownership and permissions, ensuring Mestan can manage tasks and members for her garden.


## Dependencies

- User Management (FR 1.2 – 1.4)
- Role-Based Access Control – Garden Member & Manager Roles (FR 7.1.4.2, 7.1.4.4, 7.2.1.1 – 7.2.1.3) 
- Community Forum Module (FR 5.1)
- Task Assignment & Tracking (FR 2.1 – 2.8)
- Notification System (FR 6.1 , 7.1.4.9)
- Accessibility & Inclusive Design (FR 13.5, 14.2 – 14.5)

---

| Version | Created By       | Create Date | Reviewer         | Review Date  |
|---------|------------------|-------------|------------------|--------------|
| 1.0     | Burak Altunay  | 05.03.2025  | Ceylanberk Tola | 06.03.2025   |
| 2.0     | Ceylanberk Tola  | 27.03.2025  | Burak Altunay  | 03.04.2025   |
| 3.0     | Başak Tepe | 14.10.2025  | Ceylanberk Tola  | 14.10.2025  |

