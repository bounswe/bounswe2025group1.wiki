# Garden Management - Use Case Diagram

```mermaid
flowchart TD
    %% Actors
    Member[Member]
    Manager[Manager]
    Worker[Worker]
    Moderator[Moderator]

    %% Garden Management Use Cases (grouped in a subgraph)
    subgraph "Garden Management"
        UC_Create((Create Garden))
        UC_Assign((Assign Manager Role))
        UC_ManageGarden((Manage Garden))
        UC_Invite((Invite Members))
        UC_ExecuteTasks((Execute Tasks))
        UC_AcceptDecline((Accept/Decline Task))
        UC_UpdateStatus((Update Task Status))
        UC_LogSchedules((Log Harvest/Maintenance))
        UC_ForumParticipation((Participate in Forum))
        UC_Remove((Remove Garden))
    end

    %% Relationships
    Member --> UC_Create
    UC_Create -- "<<include>>" --> UC_Assign
    UC_Assign --> Manager

    Manager --> UC_ManageGarden
    Manager --> UC_Invite

    Worker --> UC_ExecuteTasks
    UC_ExecuteTasks -- "<<include>>" --> UC_AcceptDecline
    UC_ExecuteTasks -- "<<include>>" --> UC_UpdateStatus
    UC_ExecuteTasks -- "<<include>>" --> UC_LogSchedules
    UC_ExecuteTasks -- "<<include>>" --> UC_ForumParticipation

    Moderator --> UC_Remove
