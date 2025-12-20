```mermaid 
classDiagram
    %% --- ENUMS / CHOICES ---
    class ProfileRole {
        <<enumeration>>
        ADMIN
        MODERATOR
        MEMBER
        GUEST
    }

    class GardenRole {
        <<enumeration>>
        MANAGER
        WORKER
    }

    class TaskType {
        <<enumeration>>
        HARVEST
        MAINTENANCE
        CUSTOM
    }

    class EventVisibility {
        <<enumeration>>
        PRIVATE
        PUBLIC
    }

    class AttendanceStatus {
        <<enumeration>>
        GOING
        NOT_GOING
        MAYBE
    }

    %% --- CORE USER MANAGEMENT ---
    class User {
        %% Built-in Django User
        +String username
        +String email
        +String password
        +date_joined
    }

    class Profile {
        -OneToOneField user
        -ImageField profile_picture
        -BinaryField profile_picture_data
        -String location
        -ProfileRole role
        -ManyToManyField following
        -ManyToManyField blocked_users
        -boolean receives_notifications
        -boolean is_private
        +follow(profile)
        +unfollow(profile)
        +is_following(profile)
        +is_blocked(profile)
    }

    class DeviceFingerprint {
        -ForeignKey user
        -String device_name
        -String device_identifier
        -String ip_address
        -boolean is_trusted
    }

    class LoginOTP {
        -ForeignKey user
        -String otp_code
        -String device_identifier
        -datetime expires_at
        -boolean is_used
        +is_valid()
    }

    class Badge {
        -String key
        -String name
        -String description
        -JSON requirement
    }

    class UserBadge {
        -ForeignKey user
        -ForeignKey badge
        -datetime earned_at
    }

    %% --- GARDEN MANAGEMENT ---
    class Garden {
        -String name
        -String description
        -float latitude
        -float longitude
        -boolean is_public
    }

    class GardenImage {
        -ForeignKey garden
        -BinaryField data
        -boolean is_cover
    }

    class GardenMembership {
        -ForeignKey user
        -ForeignKey garden
        -GardenRole role
        -String status
        -datetime joined_at
    }

    class CustomTaskType {
        -ForeignKey garden
        -String name
        -String description
    }

    class Task {
        -ForeignKey garden
        -String title
        -TaskType task_type
        -ForeignKey custom_type
        -ForeignKey assigned_by
        -ManyToManyField assigned_to
        -String status
        -datetime due_date
        -boolean is_recurring
        -String recurrence_period
        -ForeignKey parent_task
        +is_parent_task()
        +get_next_due_date()
    }

    %% --- EVENTS ---
    class GardenEvent {
        -ForeignKey garden
        -String title
        -datetime start_at
        -EventVisibility visibility
        -String event_category
        -ForeignKey created_by
    }

    class EventAttendance {
        -ForeignKey event
        -ForeignKey user
        -AttendanceStatus status
    }

    %% --- FORUM & SOCIAL ---
    class ForumPost {
        -String title
        -String content
        -ForeignKey author
        -ForeignKey best_answer
        -boolean is_deleted
        +delete()
    }

    class Comment {
        -ForeignKey forum_post
        -String content
        -ForeignKey author
        -boolean is_deleted
        +delete()
    }

    class ForumPostImage {
        -ForeignKey post
        -BinaryField data
    }

    class CommentImage {
        -ForeignKey comment
        -BinaryField data
    }

    class ForumPostLike {
        -ForeignKey user
        -ForeignKey post
    }

    class CommentLike {
        -ForeignKey user
        -ForeignKey comment
    }

    class Report {
        -ForeignKey reporter
        -GenericForeignKey content_object
        -String reason
        -String description
        -boolean reviewed
        -boolean is_valid
    }

    class Notification {
        -ForeignKey recipient
        -String message
        -String category
        -boolean read
    }

    %% --- RELATIONSHIPS ---

    %% User & Profile
    User "1" *-- "1" Profile : has
    Profile "1" --> "*" Profile : follows/blocks
    
    %% Security & Badges
    User "1" *-- "*" DeviceFingerprint : has
    User "1" *-- "*" LoginOTP : has
    User "1" *-- "*" UserBadge : earns
    Badge "1" -- "*" UserBadge : awarded as

    %% Garden Core
    Garden "1" *-- "*" GardenImage : contains
    Garden "1" *-- "*" GardenMembership : has members
    User "1" *-- "*" GardenMembership : member of
    
    %% Tasks
    Garden "1" *-- "*" CustomTaskType : defines
    Garden "1" *-- "*" Task : contains
    CustomTaskType "1" -- "*" Task : types
    User "1" -- "*" Task : assigns
    User "*" -- "*" Task : assigned to
    Task "1" -- "*" Task : recurs from (parent)

    %% Events
    Garden "1" *-- "*" GardenEvent : hosts
    User "1" -- "*" GardenEvent : creates
    GardenEvent "1" *-- "*" EventAttendance : tracks
    User "1" -- "*" EventAttendance : votes

    %% Forum
    User "1" -- "*" ForumPost : authors
    User "1" -- "*" Comment : authors
    ForumPost "1" *-- "*" Comment : contains
    ForumPost "1" -- "0..1" Comment : best answer
    ForumPost "1" *-- "*" ForumPostImage : has
    Comment "1" *-- "*" CommentImage : has

    %% Likes & Reports
    User "1" -- "*" ForumPostLike : likes
    ForumPost "1" -- "*" ForumPostLike : has
    User "1" -- "*" CommentLike : likes
    Comment "1" -- "*" CommentLike : has
    User "1" -- "*" Report : creates
    
    %% Notifications
    User "1" *-- "*" Notification : receives

```