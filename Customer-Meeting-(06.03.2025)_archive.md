# CUSTOMER MEETING
## Details 
📅 Date: 06/03/2025

📍 Location: Google Meet

🕐 Duration: 20.00 - 21.00

📝 Note Taker: Bahadır Kuşcan

## 👥 Attendees:
- [ ] Süleyman Tolga Acar
- [x] Burak Altunay
- [x] Eymen Esad Çeliktürk
- [x] Ahmet Ayberk Durak 
- [x] Şimal Güven
- [ ] Mert Emre Işın
- [x] İnan Kazancı
- [x] Muhittin Köybaşı
- [x] Berat Sayın
- [x] Bahadır Kuşcan
- [x] Başak Tepe
- [x] Ceylanberk Tola

## Agenda
- Features requested by the customer
- Clarification questions by the stakeholders

## Discussion Topics

### Questions and Answers
**Q**: How many gardens should there be in the platform?  
**A**: There should be multiple gardens, users should be able to join one or more gardens.

**Q**: How should be the administration system? Should there be multiple "admins" of a garden?  
**A**: There could be owner changes. Moderation system makes sense. There might be a garden opened that does not actually exist and the system might be abused, these gardens could be reported by the users and removed by the moderators. There should also be a system admin. Every member should be able to create a garden which should automatically make them the "admin" of the garden, they should also be able to become members of other gardens.

**Q**: Should there be guests in the system? If yes, what capabilities should they have?  
**A**: Yes there should be guests. They should be able to read the forum and they shouldn't be able to do things that requires an account.

**Q**: What kind of information should be required for registration?   
**A**: E-mail, username, name and surname, password, location (optional) could be asked from the user.

**Q**: What kind of information should be required for creating a garden?  
**A**: Garden type, what is it used for, name, description should be required. Address of the garden should be **strictly** required. Tasks can be created later on.

**Q**: Should a moderator approval be necessary for creating a garden?  
**A**: No, users are trusted and gardens are reported if they are wrong.

**Q**: Should there be deadlines for tasks?  
**A**: Yes, tasks should also have titles and descriptions.

**Q**: Should there be a "do not disturb" mode where you disallow other users to assign tasks to you?  
**A**: Tasks should be approved by the assignee.

**Q**: Should the users be able to assign tasks to multiple users?  
**A**: Yes.

**Q**: Should tasks without any assignees be supported?  
**A**: There can be tasks without any assignees that works on a voluntary basis. Users can also assign tasks to themselves.

**Q**: What should be the task types?  
**A**: If tasks are of a small number of types it might be good to specify and filter. I don't think there would be lots of task types. There may be some types that are not specific along with subtypes which are more detailed. Choosing types are up to you, they don't need to be too many. Descriptions will be required when creating a task but it can be beneficial for finding ease.

**Q**: Should there be task statuses like "accepted", "pending" and "completed"?  
**A**: Yes, users should be able to see the tasks assigned to them that are pending, completed etc.

**Q**: Should any member of a garden be able to create tasks?   
**A**: More than one manager for a garden should be allowed and they should be able to create and assign tasks. Other members should be able to close tasks when they are completed.

**Q**: Which information should be allowed to change in the user profile?  
**A**: All information is open to change.

### Further Decisions
Here is a list of decisions that are taken according to the suggestions of the stakeholders and the customer:
- **Administration System:** Platform admins and garden admins should be distinct terms.
  - **Platform Management**
    - **System Administrator:** There should be a single (or a few) system administrator(s) who has **full control** over the platform. **Moderator accounts** and **system related issues** should **only** be managed by the system administrator(s).
    - **Moderators:** There should a variable number of moderators (a large number of moderators might be needed) who are authorized to manage **forums** (delete inappropriate content etc.), **gardens** (receive user reports and remove gardens accordingly) and **members** (such as banning users who abuse the system).
    - **Members:** Users who registrated to the platform should become members. They should be able to request joining a garden, leave a garden, create a garden and post and read the forum.
    - **Guests:** Users who use the platform without an account should be able to read the forum posts.
  - **Garden Management**
    - **Managers:** User who created the garden should automatically be a manager of the garden. Managers should be able to make other members of the garden managers. Managers should have full control over their garden (assigning tasks, accepting/removing members from the garden etc.).
    - **Workers:** Members who are accepted to the garden should be workers. They should be able to accept/decline tasks assigned by a manager and update the status of the tasks.

- There should be a **calendar** structure, deadlines are not sufficient since there might be tasks that need to be done on a specific date.
- A worker should be allowed to be assigned to a **single** task at a given time.
- Nearby gardens can be recommended to the user to join if the user provided their location.
- There should be optional profile pictures for users which would look good in the forum.
- Users should be able to follow each other to filter forum posts to see the posts by the users followed by them.
- There should be some number of built-in task types and an option for creating custom task types.

### Actions

| # | Details                          | Assignee(s)      | Deadline     | Related Issues                                                                                                                                    |
|---|----------------------------------|------------------|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | Revise the Project Requirements | İnan Kazancı     | 09.03.2025   | [#44](https://github.com/bounswe/bounswe2025group1/issues/44)                                                                                     |


### Version History

| Version | Written By              | Create Date | Reviewer          | Review Date  |
|---------|-------------------------|------------|-------------------|--------------|
| 1.0     | Bahadır Kuşcan         | 06/03/2025 | Ceylanberk Tola   | 06/03/2025   |
| 2.0     | Süleyman Tolga Acar    | 24/03/2025 | Ceylanberk Tola   | 25/03/2025   |
