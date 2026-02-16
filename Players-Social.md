## Overview

Methods for retrieving public player information, managing social connections, and accessing community features within the Wolfy game ecosystem.

## Player Search & Lookup

### Search Users (Autocomplete)

**Method:** `SearchUsers(searchTerm string)`

**Purpose:** Find players by username with autocomplete functionality for friend finding and user discovery.

**Parameters:**
- `searchTerm`: Username or partial username (minimum 2 characters)

**Returns:** `[]AutocompleteUser`

**Response Fields:**
- `ID`: User's unique identifier (UUID)
- `Username`: User's display name

**Example Usage:**
```go
// Search for players matching a username pattern
users, err := client.SearchUsers("player")
if err != nil {
    // Handle error appropriately
}

// Process search results
matchingUsers := users // Array of AutocompleteUser
```

**Behavior Notes:**
- Returns maximum 20 results
- Results sorted by relevance
- Case-insensitive matching

---

### Get Public Profile

### 1. Get Public Profile (`GetPlayerInfo`)

Retrieves the public profile, statistics, and recent game history for a specific player.

**Function Signature:**
```go
func (c *Client) GetPlayerInfo(usernameOrID string) (*PlayerInfoResponse, error)
```

*   **`usernameOrID`**: The exact username (e.g., "WolfyAdmin") OR the unique UUID string.

**Returns:** A `PlayerInfoResponse` struct containing:
*   `User`: Basic info (Rank, XP, Bio).
*   `Statistics`: Win rates, role stats, and kill counts.
*   `History`: A list of recent games played.

**Example:**
```go
// Lookup by Username
player, err := client.GetPlayerInfo("SOMEONE")
if err != nil {
    log.Fatal("Player not found:", err)
}

fmt.Printf("Found %s (Rank %d)\n", player.User.Username, player.User.Rank)

// Check their last game
if len(player.History) > 0 {
    lastGame := player.History[0]
    fmt.Printf("Last played role: %s (Winner: %t)\n", lastGame.Role, lastGame.Winner)
}
```

### 2. Find User ID (`GetUserID`)

Many API functions (like `AddFriend` or `GetUserSkin`) require a **User ID** (UUID), not a username. This helper function resolves a username to its ID.

**Function Signature:**
```go
func (c *Client) GetUserID(username string) (string, error)
```

**Example:**
```go
id, err := client.GetUserID("MyBestFriend")
if err != nil {
    log.Fatal("User does not exist")
}
fmt.Println("User ID is:", id) // e.g., "123e4567-e89b-..."
```

## Friend Management

These methods allow you to manage your friend list.

### 1. List Friends (`GetFriendList`)

Retrieves the IDs of all users currently on your friend list.

**Function Signature:**
```go
func (c *Client) GetFriendList() ([]string, error)
```

**Returns:** A slice of strings (`[]string`), where each string is a User ID.

### 2. Add Friend (`AddFriend`)

Sends a friend request to a specific user.

**Function Signature:**
```go
func (c *Client) AddFriend(userID string) (*MessageResponse, error)
```

*   **`userID`**: The UUID of the player you want to add. (Use `GetUserID` to find this first).

**Example:**
```go
targetUser := "NewFriend123"

// 1. Get ID
id, _ := client.GetUserID(targetUser)

// 2. Send Request
resp, err := client.AddFriend(id)
if err != nil {
    log.Println("Could not send request:", err)
} else {
    fmt.Println(resp.Message) // "Friend request sent."
}
```

### 3. Remove Friend (`RemoveFriend`)

Removes a user from your friend list.

**Function Signature:**
```go
func (c *Client) RemoveFriend(userID string) (*MessageResponse, error)
```

## Social Leaderboards

### Get Friend Leaderboard (`GetFriendLeaderboard`)

Retrieves a leaderboard composed **only** of your friends. This allows you to compare Rank, XP, and Elo directly with people you know.

**Function Signature:**
```go
func (c *Client) GetFriendLeaderboard() ([]LeaderboardEntry, error)
```

**Returns:** A slice of `LeaderboardEntry` structs sorted by rank.

**Example:**
```go
friends, err := client.GetFriendLeaderboard()
if err != nil {
    log.Fatal(err)
}

fmt.Println("--- Friend Rankings ---")
for i, f := range friends {
    fmt.Printf("#%d: %s (XP: %d)\n", i+1, f.Username, f.XP)
}
```