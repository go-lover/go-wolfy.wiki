## Overview

Methods for accessing authenticated user information and managing account settings including profile data, credentials, and preferences.

## Account Information Retrieval

### Public Profile Data

**Method:** `GetSelfInfo()`

**Purpose:** Retrieves public player statistics visible on leaderboards and to other players.

**Returns:** `*PlayerInfoResponse`

**Key Data:**
- Player username and rank
- Experience points and game history
- Public statistics and achievements
- Current equipped skin information

**Example:**
```go
// Retrieve public profile information
info, err := client.GetSelfInfo()
if err != nil {
    // Handle error
}

// Access public player data
username := info.User.Username
playerRank := info.User.Rank
```

### Private Account Details

**Method:** `GetAccountDetails()`

**Purpose:** Retrieves sensitive account information only accessible to the authenticated user.

**Returns:** `*UserAccountInfo`

**Key Data:**
- Registered email address
- Currency balances (Coins and Moons)
- Skin slot configurations
- Account security settings
- Subscription status
- Ban status and history

**Example:**
```go
// Retrieve private account information
details, err := client.GetAccountDetails()
if err != nil {
    // Handle error
}

// Access sensitive account data
email := details.Email
coinBalance := details.Coins
moonBalance := details.Moons
```

## Account Management

### Credential Updates

**Warning:** These methods permanently modify account credentials. Implement proper error handling and user confirmation.

***

#### Change Username

**Method:** `ChangeUsername(newUsername string)`

**Parameters:**
- `newUsername`: Desired display name (3-20 characters)

**Returns:** `*MessageResponse`

**Validation:**
- Username availability
- Character length requirements
- Profanity filtering

***

#### Change Email

**Method:** `ChangeEmail(newEmail string)`

**Parameters:**
- `newEmail`: Valid email address format

**Returns:** `*MessageResponse`

**Process:**
- Email format validation
- Confirmation email sent
- Email verification required

***

#### Change Password

**Method:** `ChangePassword(oldPassword, newPassword string)`

**Parameters:**
- `oldPassword`: Current password for verification
- `newPassword`: New password meeting security requirements

**Returns:** `*MessageResponse`

**Requirements:**
- Minimum 8 characters
- Mixed case recommended
- No personal information