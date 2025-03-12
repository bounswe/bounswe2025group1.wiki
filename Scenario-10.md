# User Persona
**Emma Davis (28) – A school teacher and community gardening enthusiast from Portland, Oregon.**

Emma is passionate about urban gardening and volunteers at a local community garden. Due to her busy schedule, she needs an efficient way to manage her gardening tasks, stay updated on weather conditions, and collaborate with other gardeners. She prefers minimal but essential notifications to avoid distractions.

## Goals
- Emma wants to receive email notifications for urgent gardening tasks and extreme weather alerts that might affect the plants.
- Emma wants to customize her notification preferences to reduce unnecessary updates.
- Emma wants to stay informed about replies to her discussions on the community forum.

## Scenario: (4.2) Personalized Notifications for Gardening Tasks, Weather Alerts, and Community Interactions

1. Emma logs into the **Community Garden Planner** platform.
2. She navigates to the **Settings** section and selects **Notification Preferences**.
3. (4.2.2) Emma customizes her notifications as follows:
   
   **Email Notifications:**
   - ✅ Urgent Gardening Tasks (e.g., watering during heatwaves, pest control alerts)
   - ✅ Severe Weather Alerts (e.g., frost warnings, storms)
   - ❌ General Gardening Updates
   - ✅ Replies to Forum Discussions
   
   **In-App Notifications:**
   - ✅ All Gardening Task Updates
   - ✅ Weather Alerts
   - ✅ Forum Activity (New comments, reactions)

4. Emma saves her preferences.

### Notification Triggers & Actions

#### (4.2.1) Extreme Weather Alert
Three days later, a frost warning is issued for Portland. The system detects the temperature drop using a weather API.

- Emma receives an email notification:
  
  *"Frost Alert! Temperature is expected to drop below freezing tonight. Protect your plants with covers."*
  
- Emma logs into the platform and schedules a task to cover the plants in the garden.

#### Gardening Task Update
The next morning, a garden administrator assigns a pest control task that requires immediate attention.

- Emma receives an email notification:
  
  *"Urgent Gardening Task: Pest infestation detected in the vegetable bed. Please check and take necessary actions."*
  
- She goes to the garden and helps other volunteers address the issue.

#### Forum Discussion Update
That evening, Emma’s forum post about "Best organic pesticides for community gardens" receives a useful response.

- Emma receives another email notification:
  
  *"You have a new reply on your forum post: 'Best organic pesticides for community gardens'"*
  
- She logs in to review the advice and engages in the discussion.

### Adjusting Notification Preferences
A week later, Emma decides that she no longer needs email notifications for forum discussions but still wants them for gardening tasks and weather alerts.

- She updates her **Notification Preferences** to disable forum replies via email while keeping them in-app.

## 🌱 Outcome:
- Emma received customized notifications tailored to her gardening needs.
- She avoided unnecessary distractions by disabling non-critical notifications.
- Weather alerts and task updates helped Emma protect the garden efficiently.
- She successfully engaged in the gardening community while maintaining her schedule.
