```mermaid 
classDiagram
    %% User Management Classes
    class User {
        -int userId
        -String email
        -String username
        -String name
        -String surname
        -String password
        -String profilePicture
        +register()
        +login()
        +logout()
        +editProfile()
        +uploadProfilePicture()
        +followUser()
        +unfollowUser()
    }

    %% Task Management Classes
    class Task {
        -int taskId
        -String title
        -String description
        -DateTime deadline
        -TaskStatus status
        -TaskType type
        -Set<User> assignees
        -boolean isCustom
        -String harvestType     %% Only for HARVEST tasks
        -double harvestAmount   %% Only for HARVEST tasks
        +create()
        +update()
        +delete()
        +changeStatus()
        +assignUser()
    }

    %% Garden Management Classes
    class Garden {
        -int gardenId
        -String name
        -String description
        -String location
        -double size
        -boolean isPublic
        +create()
        +update()
        +delete()
        +acceptMember()
        +removeMember()
        +appointManager()
    }

    class GardenMembership {
        -int membershipId
        -DateTime joinDate
        -GardenRole role
        +requestJoin()
        +leave()
        +changeRole()
        +getRole()
    }
    
    class Plant {
        -int plantId
        -String name
        -String species
        -String careInstructions
        -String photoUrl
        -String growthStage
        +add()
        +update()
        +getDetails()
        +uploadPhoto()
        +logWatering()
    }

    %% Forum and Communication Classes
    class ForumPost {
        -int postId
        -String title
        -String content
        -DateTime postedDate
        -DateTime lastEditedDate
        +create()
        +edit()
        +delete()
        +report()
    }

    class Comment {
        -int commentId
        -String content
        -DateTime postedDate
        +create()
        +edit()
        +delete()
        +report()
    }

    class Notification {
        -int notificationId
        -String content
        -NotificationType type
        -DateTime sentDate
        -boolean isRead
        +send()
        +markAsRead()
        +delete()
    }

    %% Enum Classes
    class TaskStatus {
        <<enumeration>>
        PENDING
        IN_PROGRESS
        COMPLETED
    }

    class AssignmentStatus {
        <<enumeration>>
        ASSIGNED
        ACCEPTED
        DECLINED
        COMPLETED
    }

    class GardenRole {
        <<enumeration>>
        MANAGER
        WORKER
    }

    class NotificationType {
        <<enumeration>>
        TASK_UPDATE
        WEATHER_ALERT
        FORUM_ACTIVITY
        MAINTENANCE_REMINDER
        DEADLINE_APPROACHING
        NEW_MEMBER_REQUEST
        HARVEST_READY
    }

    class SystemRole {
        <<enumeration>>
        SYSTEM_ADMINISTRATOR
        MODERATOR
        MEMBER
        GUEST
    }
    
    class TaskType {
        <<enumeration>>
        MAINTENANCE
        HARVEST
    }

    %% Relationships
    User "1" -- "*" User : follows
    User "*" -- "1" SystemRole : has
    User "1" -- "*" Notification : receives

    User "1" -- "*" ForumPost : creates
    User "1" -- "*" Comment : creates
    ForumPost "1" -- "*" Comment : has
    Garden "1" -- "*" ForumPost : contains

    Garden "1" -- "*" Task : contains
    Task "1" -- "1" User : createdBy
    User "1" -- "*" Task : assigned

    Garden "1" -- "*" GardenMembership : has
    User "1" -- "*" GardenMembership : memberOf
    GardenMembership "*" -- "1" GardenRole : has

    Garden "1" -- "*" Plant : has

```