Created by: Bahadır, Başak

Date: 18.03.2025

```mermaid
sequenceDiagram
    participant Guest
    participant Member
    participant Moderator
    participant ForumSystem
    participant Database
    
    rect rgb(200, 200, 255)
    note right of ForumSystem: Viewing a Post
    Guest->>ForumSystem: Request to view post
    ForumSystem->>Database: Retrieve post data
    Database-->>ForumSystem: Send post data
    ForumSystem-->>Guest: Display post
    
    Member->>ForumSystem: Request to view post
    ForumSystem->>Database: Retrieve post data
    Database-->>ForumSystem: Send post data
    ForumSystem-->>Member: Display post
    
    Moderator->>ForumSystem: Request to view post
    ForumSystem->>Database: Retrieve post data
    Database-->>ForumSystem: Send post data
    ForumSystem-->>Moderator: Display post
    end

    rect rgb(200, 255, 200)
    note right of ForumSystem: Posting to Forum
    Member->>ForumSystem: Initiate "Create Post"
    ForumSystem->>Member: Display post form
    Member->>ForumSystem: Submit post content
    ForumSystem->>Database: Store post
    Database-->>ForumSystem: Confirm save
    ForumSystem-->>Member: Confirm post creation
    end

    rect rgb(255, 200, 200)
    note right of ForumSystem: Commenting on a Post
    Member->>ForumSystem: Initiate "Comment on Post"
    ForumSystem->>Member: Display comment box
    Member->>ForumSystem: Submit comment
    ForumSystem->>Database: Save comment
    Database-->>ForumSystem: Confirm save
    ForumSystem-->>Member: Confirm comment posted
    end

    rect rgb(255, 255, 200)
    note right of ForumSystem: Editing a Post
    Member->>ForumSystem: Initiate "Edit Post"
    ForumSystem->>Database: Retrieve post data
    Database-->>ForumSystem: Send post data
    ForumSystem->>Member: Display edit form
    Member->>ForumSystem: Submit updated post
    ForumSystem->>Database: Update post content
    Database-->>ForumSystem: Confirm update
    ForumSystem-->>Member: Confirm post edited
    end

    rect rgb(200, 255, 255)
    note right of ForumSystem: Reporting a Post
    Member->>ForumSystem: Click "Report Post"
    ForumSystem->>Moderator: Notify report
    Moderator-->>ForumSystem: Acknowledge report
    ForumSystem-->>Member: Confirm report submitted
    end

    rect rgb(255, 200, 255)
    note right of ForumSystem: Moderating a Post
    Moderator->>ForumSystem: Open "Moderation Panel"
    ForumSystem->>Database: Fetch reported posts
    Database-->>ForumSystem: Send reported posts
    ForumSystem-->>Moderator: Display reported posts
    end

    rect rgb(255, 150, 150)
    note right of ForumSystem: Removing a Post
    Moderator->>ForumSystem: Select "Remove Post"
    ForumSystem->>Database: Delete post data
    Database-->>ForumSystem: Confirm deletion
    ForumSystem-->>Moderator: Confirm post removed
    end

    rect rgb(150, 150, 255)
    note right of ForumSystem: Banning a User
    Moderator->>ForumSystem: Select "Ban User"
    ForumSystem->>Database: Update user status
    Database-->>ForumSystem: Confirm ban
    ForumSystem-->>Moderator: Confirm user banned
    end
```