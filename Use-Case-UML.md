@startuml
left to right direction

actor User
actor Member
actor Guest
actor Moderator
actor SystemAdministrator
actor Manager
actor Worker
actor WeatherAPI

rectangle "Community Garden Planner" {
    
    rectangle "User Management" {
        (Register) as UC1
        (Login) as UC2
        (Edit Profile) as UC3
        (Upload Profile Picture) as UC4
        (Follow Users) as UC5
        (Filter Forum Feed) as UC6
        (Recommend Nearby Gardens) as UC7
    }

    rectangle "Task Assignments & Tracking" {
        (Create Task) as UC8
        (Assign Task) as UC9
        (Update Task) as UC10
        (Delete Task) as UC11
        (Track Task Progress) as UC12
        (Accept/Decline Task) as UC13
        (Task Notifications) as UC14
        (Predefined & Custom Task Types) as UC15
        (Tasks with Deadlines) as UC16
        (Self-Assign Tasks) as UC17
    }

    rectangle "Harvest & Maintenance Scheduling" {
        (Log Harvest Data) as UC18
        (Schedule Maintenance) as UC19
        (Maintenance Reminders) as UC20
        (Task Calendar View) as UC21
    }

    rectangle "Weather-Based Gardening Reminders" {
        (Fetch Weather Data) as UC22
        (Send Weather Alerts) as UC23
    }

    rectangle "Community Forum" {
        (Create Forum Post) as UC24
        (Edit Forum Post) as UC25
        (Delete Forum Post) as UC26
        (Comment on Forum Post) as UC27
        (Report Inappropriate Post) as UC28
        (Moderate Forum Content) as UC29
        (Read-Only Access for Guests) as UC30
    }

    rectangle "Notifications" {
        (Receive Notifications) as UC31
        (Enable/Disable Notifications) as UC32
        (Task Deadline Reminders) as UC33
    }

    rectangle "Role-Based Access Control" {
        (Manage Moderators) as UC34
        (Ban User) as UC35
        (Close Garden) as UC36
        (System Admin Full Control) as UC37
    }

    rectangle "Garden Management" {
        (Manage Gardens) as UC38
        (Manage Tasks) as UC45
        (Manage Members) as UC39
        (Accept Members) as UC40
        (Appoint Extra Managers) as UC44
        (Remove Members) as UC41
        (Assign Tasks) as UC42
        (Create Gardens) as UC43
        (Create Tasks) as UC46
        (Delete Tasks) as UC47
        (Modify Tasks) as UC48
    }

    ' User Roles
    User --|> Member
    User --|> Guest
    User --|> Moderator
    User --|> SystemAdministrator
    Member --|> Manager
    Member --|> Worker
    
    ' User Management Use Cases
    Guest --> UC1
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    User --> UC6
    User --> UC7

    ' Task Assignments & Tracking Use Cases
    Member --> UC8
    Member --> UC9
    Member --> UC10
    Member --> UC11
    Member --> UC12
    Member --> UC13
    Member --> UC14
    Member --> UC15
    Member --> UC16
    Member --> UC17

    ' Harvest & Maintenance Scheduling Use Cases
    Member --> UC18
    Member --> UC19
    Member --> UC20
    Member --> UC21

    ' Weather API Use Cases
    WeatherAPI --> UC22


    ' Community Forum Use Cases
    Member --> UC24
    Member --> UC25
    Member --> UC26
    Member --> UC27
    Member --> UC28
    Moderator --> UC29
    Guest --> UC30

    ' Notifications Use Cases
    User --> UC31
    User --> UC32
    User --> UC33

    ' Role-Based Access Control Use Cases
    SystemAdministrator --> UC34
    SystemAdministrator --> UC35
    SystemAdministrator --> UC36
    SystemAdministrator --> UC37

    ' Garden Management Use Cases
    Manager --> UC38
    Manager --> UC39
    Manager --> UC40
    Manager --> UC41
    Manager --> UC42
    Manager --> UC43
    Manager --> UC44
    Manager --> UC45
    Manager --> UC46
    Manager --> UC47
    Manager --> UC48

    ' Include Relationships (Mandatory Dependencies)
    UC39 ..> UC40 : <<include>>
    UC39 ..> UC41 : <<include>>
    UC39 ..> UC44 : <<include>>
    UC45 ..> UC42 : <<include>>
    UC45 ..> UC46 : <<include>>
    UC45 ..> UC47 : <<include>>
    UC46 ..> UC48 : <<include>>

    ' Extend Relationships (Optional Features)

    UC16 ..|> UC14 : <<extend>>
    UC20 ..|> UC19 : <<extend>>
    UC23 ..|> UC22 : <<extend>>
    UC29 ..|> UC28 : <<extend>>
    UC33 ..|> UC31 : <<extend>>
    UC37 ..|> UC34 : <<extend>>
    UC41 ..|> UC39 : <<extend>>
    UC48 ..|> UC46 : <<extend>>
}
@enduml