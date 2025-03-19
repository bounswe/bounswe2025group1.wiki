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
        +filterForumFeed()
    }

        class Task {
        <<abstract>>
        -int taskId
        -String title
        -String description
        -DateTime date or deadline
        -TaskStatus status
        -AssignmentStatus assignmentStatus
        -Set<User> assignees
        +create()
        +update()
        +delete()
        +changeStatus()
        +assignUser()
        +acceptTask()
        +declineTask()
    }

    class HarvestTask {
        -Map<Plant, double> harvestAmounts
    }
    
    class MaintenanceTask {
        -String maintenanceType
    }

    class CustomTask {
        -String customType
    }

    Task <|-- HarvestTask
    Task <|-- MaintenanceTask
    Task <|-- CustomTask

     class WeatherService {
        -String weatherData
        +fetchWeatherData()
        +sendWeatherAlerts()
    }

    class ForumFeed {
        +filterByFollowedUsers()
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
        +add()
        +update()
        +getDetails()
        +uploadPhoto()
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

     %% Garden Roles (Now Properly Defined)
    class GardenRole {
        <<abstract>>
    }

    class Manager {
        + manageGarden()
        + assignTasks()
        + acceptOrRemoveMembers()
        + createCustomTasks()
        + editGardenDetails()
    }

    class Worker {
        + acceptOrDeclineTask()
        + completeAssignedTask()
        + logMaintenance()
        + logHarvest()
        + commentOnGardenForum()
    }
    
    GardenRole <|-- Manager
    GardenRole <|-- Worker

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
        <<abstract>>
    }
    
    
    class SystemAdministrator {
        + manageUsers()
        + manageForums()
        + closeGarden()
        + appointModerators()
    }

    class Moderator {
        + reviewReport()
        + deleteInappropriateContent()
        + banUser()
    }

    class Member {
        + requestJoinGarden()
        + leaveGarden()
        + createTask()
        + acceptTask()
        + commentOnForum()
        + logHarvest()
    }

    class Guest {
        + viewPublicPosts()
        + viewPublicGardens()
        + register()
    }
    
    SystemRole <|-- SystemAdministrator
    SystemRole <|-- Moderator
    SystemRole <|-- Member
    SystemRole <|-- Guest
    
 
    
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
    
    WeatherService "*" -- "1" Notification : sends alerts
    Notification "*" -- "1" User : received by
    ForumFeed "1" -- "*" ForumPost : contains


```