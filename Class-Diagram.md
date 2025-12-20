```mermaid 
classDiagram
    %% --- DJANGO CORE & GENERIC ---
    class User {
        +username
        +email
        +password
    }

    class ContentType {
        +app_label
        +model
    }

    %% --- PROFILES ---
    class Profile {
        -OneToOne user
        -ImageField profile_picture
        -BinaryField profile_picture_data
        -String profile_picture_mime_type
        -String location
        -String role
        -ManyToMany following
        -ManyToMany blocked_users
        -Boolean receives_notifications
        -Boolean is_private
        -DateTime created_at
        -DateTime updated_at
        +follow()
        +unfollow()
    }

    %% --- GARDEN CORE ---
    class Garden {
        -String name
        -String description
        -String location
        -Float latitude
        -Float longitude
        -Boolean is_public
        -DateTime created_at
        -DateTime updated_at
    }

    class GardenImage {
        -ForeignKey garden
        -BinaryField data
        -String mime_type
        -Boolean is_cover
        -DateTime created_at
    }

    class GardenMembership {
        -ForeignKey user
        -ForeignKey garden
        -String role
        -String status
        -DateTime joined_at
        -DateTime updated_at
        %% Unique(user, garden)
    }

    %% --- TASKS ---
    class CustomTaskType {
        -ForeignKey garden
        -String name
        -String description
        -DateTime created_at
        %% Unique(garden, name)
    }

    class Task {
        -ForeignKey garden
        -String title
        -String description
        -String task_type
        -ForeignKey custom_type
        -ForeignKey assigned_by
        -ManyToMany assigned_to
        -String status
        -DateTime due_date
        -Boolean is_recurring
        -String recurrence_period
        -DateTime recurrence_end_date
        -ForeignKey parent_task
        -DateTime accepted_at
        -DateTime completed_at
        -DateTime created_at
        -DateTime updated_at
        +get_next_due_date()
    }

    %% --- EVENTS ---
    class GardenEvent {
        -ForeignKey garden
        -String title
        -String description
        -DateTime start_at
        -String visibility
        -String event_category
        -ForeignKey created_by
        -DateTime created_at
        -DateTime updated_at
    }

    class EventAttendance {
        -ForeignKey event
        -ForeignKey user
        -String status
        -DateTime responded_at
        %% Unique(event, user)
    }

    %% --- FORUM ---
    class ForumPost {
        -String title
        -TextField content
        -ForeignKey author
        -ForeignKey best_answer
        -Boolean is_deleted
        -DateTime created_at
        -DateTime updated_at
        +delete() (soft)
    }

    class Comment {
        -ForeignKey forum_post
        -TextField content
        -ForeignKey author
        -Boolean is_deleted
        -DateTime created_at
        +delete() (soft)
    }

    class ForumPostLike {
        -ForeignKey user
        -ForeignKey post
        -DateTime created_at
        %% Unique(user, post)
    }

    class CommentLike {
        -ForeignKey user
        -ForeignKey comment
        -DateTime created_at
        %% Unique(user, comment)
    }

    class Report {
        -ForeignKey reporter
        -ForeignKey content_type
        -Int object_id
        -String reason
        -String description
        -Boolean reviewed
        -Boolean is_valid
        -DateTime created_at
    }
    
    class Notification {
        -ForeignKey recipient
        -TextField message
        -String category
        -String link
        -Boolean read
        -DateTime timestamp
    }

    %% --- SECURITY & GAMIFICATION ---
    class Badge {
        -String key
        -String name
        -String description
        -String category
        -JSON requirement
    }

    class UserBadge {
        -ForeignKey user
        -ForeignKey badge
        -DateTime earned_at
        %% Unique(user, badge)
    }

    class DeviceFingerprint {
        -ForeignKey user
        -String device_name
        -String device_identifier
        -String ip_address
        -Boolean is_trusted
        -DateTime created_at
        -DateTime last_used
        %% Unique(user, device_identifier)
    }

    class LoginOTP {
        -ForeignKey user
        -String otp_code
        -String device_identifier
        -String ip_address
        -DateTime created_at
        -DateTime expires_at
        -Boolean is_used
    }

    %% --- RELATIONSHIPS ---

    %% Profile Relations
    User "1" *-- "1" Profile : has
    Profile "*" -- "*" Profile : following (M2M)
    Profile "*" -- "*" Profile : blocked_users (M2M)

    %% Garden Relations
    Garden "1" *-- "*" GardenMembership : has
    User "1" *-- "*" GardenMembership : member of
    Garden "1" *-- "*" GardenImage : contains
    
    %% Task Relations
    Garden "1" *-- "*" Task : contains
    Garden "1" *-- "*" CustomTaskType : defines
    CustomTaskType "1" -- "*" Task : types
    User "1" -- "*" Task : assigned_by (Creator)
    User "*" -- "*" Task : assigned_to (Assignees M2M)
    Task "1" -- "*" Task : parent_of (Recurring)

    %% Event Relations
    Garden "1" *-- "*" GardenEvent : hosts
    User "1" -- "*" GardenEvent : created_by
    GardenEvent "1" *-- "*" EventAttendance : tracks
    User "1" -- "*" EventAttendance : attends

    %% Forum Relations
    User "1" -- "*" ForumPost : author
    User "1" -- "*" Comment : author
    ForumPost "1" *-- "*" Comment : contains
    ForumPost "1" -- "0..1" Comment : best_answer
    User "1" -- "*" ForumPostLike : likes post
    User "1" -- "*" CommentLike : likes comment

    %% Generic Relations
    User "1" -- "*" Report : creates
    ContentType "1" -- "*" Report : defines type
    
    %% Notifications
    User "1" *-- "*" Notification : receives

    %% Security Relations
    User "1" *-- "*" DeviceFingerprint : has
    User "1" *-- "*" LoginOTP : requests
    User "1" *-- "*" UserBadge : earns
    Badge "1" -- "*" UserBadge : awarded
```