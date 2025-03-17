# User Profile Management - Use Case Diagram

```mermaid
graph TD

  User[User] -->|Sign Up with Email & Password| UC_Register[Register]
  User -->|Enter Credentials| UC_Login[Login]
  User -->|Forgot Password?| UC_ForgotPassword[Reset Password]
  User -->|Input Name, Surname, Location, etc.| UC_EnterProfile[Enter Profile Information]
  User -->|Modify Profile Details| UC_UpdateProfile[Update Profile Information]

  UC_Register -->|After Successful Registration| UC_Login
  UC_Login -->|On First Login| UC_EnterProfile
  UC_EnterProfile -->|To Update Details| UC_UpdateProfile

  subgraph "User Management"
    UC_Register
    UC_Login
    UC_ForgotPassword
  end

  subgraph "Profile Management"
    UC_EnterProfile
    UC_UpdateProfile
    UC_ChangeUsername[Change Username]
    UC_ChangeName[Change Name & Surname]
    UC_ChangePassword[Change Password]
    UC_ConfirmPassword[Confirm New Password]
    UC_UploadPicture[Upload Profile Picture]
    UC_UpdateLocation[Update Location Information]
  end

  UC_UpdateProfile -.->|Include| UC_ChangeUsername
  UC_UpdateProfile -.->|Include| UC_ChangeName
  UC_UpdateProfile -.->|Include| UC_ChangePassword
  UC_ChangePassword -->|Re-enter New Password| UC_ConfirmPassword
  UC_UpdateProfile -.->|Include| UC_UploadPicture
  UC_UpdateProfile -.->|Include| UC_UpdateLocation
