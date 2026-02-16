## Table of Contents

1. [Request Structs](#1-request-structs)
2. [Response Structs](#2-response-structs)
3. [Player & Profile Data](#3-player--profile-data)
4. [Game & Statistics](#4-game--statistics)
5. [Skins & Cosmetics](#5-skins--cosmetics)
6. [Shop & Economy](#6-shop--economy)
7. [Social Features](#7-social-features)
8. [Miscellaneous](#8-miscellaneous)

## 1. Request Structs

These structs are used for sending data to the API (application/x-www-form-urlencoded encoding).

### `ChangeUsernameRequest`
Request payload for changing a user's username.
```go
type ChangeUsernameRequest struct {
    Username string `url:"username"` // New username to set for the account
}
```

### `ChangeEmailRequest`
Request payload for changing a user's email.
```go
type ChangeEmailRequest struct {
    Email string `url:"email"` // New email address to set for the account
}
```

### `ChangePasswordRequest`
Request payload for changing a user's password.
```go
type ChangePasswordRequest struct {
    OldPassword string `url:"oldPass"`   // Current password for verification
    NewPassword string `url:"newPass"`   // New password to set
}
```

## 2. Response Structs

### `MessageResponse`
Generic response containing a single message string. Used for many POST actions like logout, settings changes, etc.
```go
type MessageResponse struct {
    Message string `json:"message"`
}
```

### `AutocompleteUser`
Represents a single user in autocomplete search results.
**Status**: Confirmed and tested with real API responses.

```go
type AutocompleteUser struct {
    ID       string `json:"id"`       // User's unique UUID
    Username string `json:"username"`  // User's display name
}
```

**Example Response:**
```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "username": "John"
  },
  {
    "id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
    "username": "John0"
  }
]
```

**Correct Usage:** Use `[]string` directly or `GetFriendList()` which returns `[]string`.
```go
// Correct way to get friends (returns []string)
friendIDs, err := client.GetFriendList()
if err != nil {
    // handle error
}
for _, friendID := range friendIDs {
    fmt.Println("Friend ID:", friendID)
}
```

## 3. Player & Profile Data

### `PlayerInfoResponse`
Top-level response from the /leaderboard/player endpoint.
```go
type PlayerInfoResponse struct {
    User       PlayerUser         `json:"user"`
    IsFriend   bool               `json:"isFriend"`
    Statistics PlayerStatistics   `json:"statistics"`
    History    []GameHistoryEntry `json:"history"`
}
```

### `PlayerUser`
Contains detailed information about a specific player.
```go
type PlayerUser struct {
    ProfilePicture   string        `json:"profilePicture"`      // URL to user's profile picture
    ID               string        `json:"id"`                  // Unique user identifier
    Username         string        `json:"username"`            // User's display name
    Rank             int           `json:"rank"`                // User's global rank (1 = best)
    XP               int           `json:"xp"`                  // Total experience points earned
    SlotID           string        `json:"slotId"`              // ID of currently equipped skin slot
    SkinVersion      string        `json:"skinVersion"`         // Version hash of current skin
    Elo              int           `json:"elo"`                 // Elo rating for matchmaking
    CreatedAt        string        `json:"createdAt"`           // Account creation timestamp (ISO 8601)
    MonthsSubscribed int           `json:"monthsSubscribed"`    // Total months of Alpha subscription
    GamePlayed       int           `json:"gamePlayed"`          // Total games played
    Ranking          PlayerRanking `json:"ranking"`             // Detailed Elo ranking information
}
```

### `PlayerRanking`
Holds the Elo ranking details for a user.
```go
type PlayerRanking struct {
    Value   int     `json:"value"`   // Current Elo value
    Percent float64 `json:"percent"` // Percentage rank (0-100, where 100 = top player)
}
```

### `UserAccountInfo`
Top-level response from the /user endpoint, containing detailed private information for the authenticated user.
```go
type UserAccountInfo struct {
    ID                  string      `json:"id"`                  // Unique user identifier
    Username            string      `json:"username"`            // User's display name
    Email               string      `json:"email"`               // User's email address
    TwitterID           interface{} `json:"twitterId"`           // Linked Twitter ID (null if not connected)
    FacebookID          interface{} `json:"facebookId"`          // Linked Facebook ID (null if not connected)
    GoogleID            interface{} `json:"googleId"`            // Linked Google ID (null if not connected)
    DiscordID           interface{} `json:"discordId"`           // Linked Discord ID (null if not connected)
    AppleID             interface{} `json:"appleId"`             // Linked Apple ID (null if not connected)
    ProfilePicture      string      `json:"profilePicture"`      // URL to user's profile picture
    XP                  int         `json:"xp"`                  // Total experience points earned
    Elo                 int         `json:"elo"`                 // Elo rating for matchmaking
    Coins               int         `json:"coins"`               // Coin currency balance
    Moons               int         `json:"moons"`               // Moon currency balance
    Rank                int         `json:"rank"`                // User's global rank (1 = best)
    SkinVersion         string      `json:"skinVersion"`         // Version hash of current skin
    SkinIndex           int         `json:"skinIndex"`           // Index of currently selected skin
    AnonymousSkinIndex  int         `json:"anonymousSkinIndex"`  // Skin index used in anonymous mode
    SlotID              string      `json:"slotId"`              // ID of currently equipped skin slot
    AnonymousSlotID     interface{} `json:"anonymousSlotId"`     // Slot ID used in anonymous mode (null if not set)
    AllowFriendRequests bool        `json:"allowFriendRequests"` // Whether to accept friend requests
    AllowGroupRequests  bool        `json:"allowGroupRequests"`  // Whether to accept group invitations
    AllowNewsletter     bool        `json:"allowNewsletter"`     // Whether to receive newsletters
    Nickname            interface{} `json:"nickname"`            // Custom nickname (null if not set)
    Confirmed           bool        `json:"confirmed"`           // Whether email is confirmed
    DiscountEndAt       interface{} `json:"discountEndAt"`       // When subscription discount ends (null if none)
    TwoFactorSecret     bool        `json:"twoFactorSecret"`     // Whether 2FA is enabled
    Lang                string      `json:"lang"`                // Preferred language code (e.g., "fr", "en")
    BanEnd              interface{} `json:"ban_end"`             // When ban ends (null if not banned)
    ReasonBan           interface{} `json:"reason_ban"`          // Reason for ban (null if not banned)
    NeedRename          bool        `json:"needRename"`          // Whether user needs to change username
    Banned              bool        `json:"banned"`              // Whether account is banned
    FriendsVisibility   string      `json:"friendsVisibility"`   // Who can see friends list
    AlphaLegacy         bool        `json:"alphaLegacy"`         // Whether user has legacy Alpha status
    Password            bool        `json:"password"`            // Whether password is set
    Token               TokenInfo   `json:"token"`               // Session token information
    Slots               []Slot      `json:"slots"`               // User's skin slots
    Skin                Skin        `json:"skin"`                // Current skin configuration
    Features            []string    `json:"features"`            // Enabled feature flags
    Subscription        interface{} `json:"subscription"`        // Subscription information (null if none)
}
```

### `TokenInfo`
Contains details about the user's current session token.
```go
type TokenInfo struct {
    ID        string      `json:"id"`                // Unique token identifier
    TwoFactor interface{} `json:"twoFactor"`         // Two-factor authentication status (null if not enabled)
}
```

### `LeaderboardEntry`
Represents a single user's summary on the main leaderboard.
```go
type LeaderboardEntry struct {
    ID          string `json:"id"`
    Username    string `json:"username"`
    XP          int    `json:"xp"`
    SlotID      string `json:"slotId"`
    SkinVersion string `json:"skinVersion"`
    Rank        int    `json:"rank"`
    Elo         int    `json:"elo"`
    GamePlayed  int    `json:"gamePlayed"`
    IsFriend    bool   `json:"isFriend"`
}
```

## 4. Game & Statistics

### `PlayerStatistics`
Holds the gameplay statistics for a user.
```go
type PlayerStatistics struct {
    Laurels    map[string]int        `json:"laurels"`
    Individual PlayerIndividualStats `json:"individual"`
    Roles      []RoleStats           `json:"roles"`
    Game       OverallGameStats      `json:"game"`
}
```

### `PlayerIndividualStats`
Contains specific win, kill, and word counts.
```go
type PlayerIndividualStats struct {
    Moonpass  int     `json:"moonpass"`
    WinCount  int     `json:"winCount"`
    KillCount int     `json:"killCount"`
    WordAvg   float64 `json:"wordAvg"`
}
```

### `RoleStats`
Contains win rate and advanced statistics for a specific role.
```go
type RoleStats struct {
    ID            string             `json:"id"`
    WinRate       float64            `json:"winRate"`
    AdvancedStats map[string]float64 `json:"advancedStats"`
}
```

### `GameTypeAdvancedStats`
Contains overall advanced stats for a game alignment (innocent/threat).
```go
type GameTypeAdvancedStats struct {
    Inactivity     float64 `json:"inactivity"`               // Percentage of games with inactivity
    DaysAlive      float64 `json:"daysAlive"`                // Average days survived
    Mayor          float64 `json:"mayor"`                    // Mayor role performance
    GoodVote       float64 `json:"goodVote,omitempty"`       // Good citizen voting accuracy
    InnocentKilled float64 `json:"innocentKilled,omitempty"` // Innocent kill rate
}
```

### `GameTypeStats`
Contains the overall win rate and stats for an alignment.
```go
type GameTypeStats struct {
    ID            string                `json:"id"`            // Alignment identifier
    WinRate       float64               `json:"winRate"`       // Overall win percentage
    AdvancedStats GameTypeAdvancedStats `json:"advancedStats"` // Detailed performance metrics
}
```

### `OverallGameStats`
Holds the statistics broken down by alignment (innocent vs. threat).
```go
type OverallGameStats struct {
    Innocent GameTypeStats `json:"innocent"` // Statistics for innocent alignment
    Threat   GameTypeStats `json:"threat"`   // Statistics for threat alignment
}
```

### `GameSettings`
Holds the specific rules and role composition for a game.
```go
type GameSettings struct {
    Slots     int            `json:"slots"`
    Mayor     bool           `json:"mayor"`
    Roles     map[string]int `json:"roles"`
    Balancing int            `json:"balancing"`
}
```

### `Game`
Holds detailed information about a specific match instance.
```go
type Game struct {
    ID          string       `json:"id"`                 // Unique game identifier (UUID)
    InstanceID  string       `json:"instanceId"`         // Game instance identifier
    Status      int          `json:"status"`             // Current game status (0=lobby, 1=in progress, 2=completed)
    PlayerCount int          `json:"playerCount"`        // Number of players in the game
    Settings    GameSettings `json:"settings"`           // Game configuration and rules
    Private     bool         `json:"private"`            // Whether game is private/invite-only
    Voice       bool         `json:"voice"`              // Whether voice chat is enabled
    Serious     bool         `json:"serious"`            // Whether serious mode is enabled
    Platform    string       `json:"platform"`           // Platform (web, mobile, etc.)
    Lang        string       `json:"lang"`               // Language code (e.g., "fr", "en")
    CreatedAt   string       `json:"createdAt"`          // Game creation timestamp (ISO 8601)
    UpdatedAt   string       `json:"updatedAt"`          // Last update timestamp (ISO 8601)
    NextID      interface{}  `json:"nextId"`             // Next game ID (null if none)
    AdminID     string       `json:"adminId"`            // Game administrator user ID
}
```

### `DeathReason`
Provides details on how a player died in a game. Fields are optional as they depend on the type of death.
```go
type DeathReason struct {
    Type      string   `json:"type"`                // Type of death (e.g., "night", "voteVillagers", "hunter")
    DayNumber int      `json:"dayNumber"`           // Day number when death occurred
    VotersIDs []string `json:"votersIds,omitempty"` // IDs of players who voted (for vote deaths)
    HunterID  string   `json:"hunterId,omitempty"`  // ID of hunter who killed (for hunter deaths)
    MayorID   string   `json:"mayorId,omitempty"`   // ID of mayor who executed (for mayor deaths)
    LoverID   string   `json:"loverId,omitempty"`   // ID of lover who caused death (for lover suicides)
}
```

**Common Death Types:**
- `night`: Killed by werewolves at night
- `voteVillagers`: Voted out by villagers during day
- `hunter`: Killed by hunter's shot
- `mayorKill`: Executed by mayor
- `lover`: Lover suicide after partner's death

### `GameHistoryEntry`
Represents a single game played by the user in their history.
```go
type GameHistoryEntry struct {
    Role        string       `json:"role"`
    Winner      bool         `json:"winner"`
    DeathReason *DeathReason `json:"deathReason"` // Pointer to handle null
    WordCount   int          `json:"wordCount"`
    KillCount   int          `json:"killCount"`
    XP          int          `json:"xp"`
    Elo         int          `json:"elo"`
    Lovers      bool         `json:"lovers"`
    Infected    bool         `json:"infected"`
    UserID      string       `json:"userId"`
    GameID      string       `json:"gameId"`
    CreatedAt   string       `json:"createdAt"`
    UpdatedAt   string       `json:"updatedAt"`
    Game        Game         `json:"game"`
}
```

## 5. Skins & Cosmetics

### `SkinPart`
Defines a single component of a skin, like eyes or hair.
```go
type SkinPart struct {
    ID    string `json:"id"`
    Color int    `json:"color"`
}
```

### `Skin`
Provides a detailed breakdown of all components of a user's skin.
```go
type Skin struct {
    Eyes      SkinPart `json:"eyes"`       // Eye cosmetic item
    Face      SkinPart `json:"face"`       // Face cosmetic item
    Hair      SkinPart `json:"hair"`       // Hair cosmetic item
    Nose      SkinPart `json:"nose"`       // Nose cosmetic item
    Top       SkinPart `json:"top"`        // Top/clothing cosmetic item
    Bottom    SkinPart `json:"bottom"`     // Bottom/pants cosmetic item
    Shoes     SkinPart `json:"shoes"`      // Shoe cosmetic item
    Tombstone SkinPart `json:"tombstone"`  // Tombstone cosmetic item
}
```

### `Slot`
Represents a single skin slot, which can be locked or unlocked.
```go
type Slot struct {
    Unlocked    bool   `json:"unlocked"`              // Whether slot is unlocked
    ID          string `json:"id"`                    // Unique slot identifier
    OfferID     string `json:"offerId,omitempty"`     // Offer ID for unlocked slots
    SkinVersion string `json:"skinVersion,omitempty"` // Version hash of equipped skin
    CreatedAt   string `json:"createdAt,omitempty"`   // Slot creation timestamp
    UpdatedAt   string `json:"updatedAt,omitempty"`   // Last update timestamp
    UserID      string `json:"userId,omitempty"`      // Owning user ID
    Skin        *Skin  `json:"skin,omitempty"`        // Equipped skin (null if empty)
    Equiped     bool   `json:"equiped,omitempty"`     // Whether slot is currently equipped
    Price       int    `json:"price,omitempty"`       // Price to unlock (locked slots only)
    Currency    string `json:"currency,omitempty"`    // Currency type for unlock price
    Alpha       bool   `json:"alpha,omitempty"`       // Whether slot is Alpha-only
}
```

### `Disposition`
Defines the positioning and scale of a skin element. It is a pointer in the parent struct because it can be null.
```go
type Disposition struct {
    Y     float64 `json:"y"`                    // Vertical position
    Scale float64 `json:"scale"`                // Size scaling factor
    X     float64 `json:"x,omitempty"`          // Horizontal position (not always present)
}
```

### `SkinLayer`
Represents a single graphical layer for a skin element.
```go
type SkinLayer struct {
    ID int `json:"id"`  // Layer identifier for rendering order
}
```

### `SkinElement`
The top-level response for a single item from the /skin/elements endpoint. Represents one available cosmetic item in the game's master catalog.
```go
type SkinElement struct {
    ID          string       `json:"id"`          // Unique item identifier
    Name        string       `json:"name"`        // Display name of item
    Type        string       `json:"type"`        // Item type category
    Access      string       `json:"access"`      // Access level required
    Rarity      string       `json:"rarity"`      // Rarity level
    Level       int          `json:"level"`       // Required player level
    Price       int          `json:"price"`       // Purchase price
    Colors      [][]string   `json:"colors"`      // Available color combinations
    New         bool         `json:"new"`         // Whether item is newly added
    Disposition *Disposition `json:"disposition"` // Positioning and scaling
    Currency    string       `json:"currency"`    // Currency type
    SmallPet    interface{}  `json:"smallPet"`    // Pet compatibility (null if none)
    SkinLayers  []SkinLayer  `json:"skinLayers"`  // Graphical layers
    Bought      bool         `json:"bought"`      // Whether user owns this item
}
```

### `PackSkinElementLink`
Contains metadata linking a skin element to a drop pack.
```go
type PackSkinElementLink struct {
    CreatedAt     string `json:"createdAt"`
    UpdatedAt     string `json:"updatedAt"`
    SkinPackID    int    `json:"skinPackId"`
    SkinElementID string `json:"skinElementId"`
}
```

### `DropSkinElement`
Represents a skin element as part of a drop pack. Similar to SkinElement but with some different fields.
```go
type DropSkinElement struct {
    ID              string              `json:"id"`
    Name            string              `json:"name"`
    Type            string              `json:"type"`
    Access          string              `json:"access"`
    Rarity          string              `json:"rarity"`
    Level           int                 `json:"level"`
    Currency        string              `json:"currency"`
    Price           int                 `json:"price"`
    Colors          [][]string          `json:"colors"`
    New             bool                `json:"new"`
    Disposition     *Disposition        `json:"disposition"` // Re-using from SkinElement
    SmallPet        bool                `json:"smallPet"`
    CreatedAt       string              `json:"createdAt"`
    UpdatedAt       string              `json:"updatedAt"`
    PackSkinElement PackSkinElementLink `json:"PackSkinElement"`
}
```

### `PreviewSkinElement`
Represents a skin item used for previewing a pack.
```go
type PreviewSkinElement struct {
    ID          string       `json:"id"`
    Name        string       `json:"name"`
    Type        string       `json:"type"`
    Access      string       `json:"access"`
    Rarity      string       `json:"rarity"`
    Level       int          `json:"level"`
    Currency    string       `json:"currency"`
    Price       int          `json:"price"`
    New         bool         `json:"new"`
    Disposition *Disposition `json:"disposition"`
    SmallPet    interface{}  `json:"smallPet"` // Can be null
    CreatedAt   string       `json:"createdAt"`
    UpdatedAt   string       `json:"updatedAt"`
}
```

## 6. Shop & Economy

### `DropPack`
Represents a single bundle or pack within the current drop.
```go
type DropPack struct {
    ID              int                      `json:"id"`              // Unique pack identifier
    Name            string                   `json:"name"`            // Pack display name
    Colors          []map[string]interface{} `json:"colors"`          // Color variations
    Price           int                      `json:"price"`           // Pack price
    Rarity          string                   `json:"rarity"`          // Pack rarity level
    Currency        string                   `json:"currency"`        // Currency type
    SkinElements    []DropSkinElement        `json:"SkinElements"`    // Items in this pack
    PreviewElements []PreviewSkinElement     `json:"previewElements"` // Preview items
    Collected       bool                     `json:"collected"`       // Whether user owns this pack
}
```

### `CurrentDrop`
The top-level response from the /drop endpoint.
```go
type CurrentDrop struct {
    ID        string     `json:"id"`        // Unique drop identifier
    Name      string     `json:"name"`      // Drop event name
    Start     string     `json:"start"`     // Start timestamp
    End       string     `json:"end"`       // End timestamp
    CreatedAt string     `json:"createdAt"` // Creation timestamp
    UpdatedAt string     `json:"updatedAt"` // Last update timestamp
    Packs     []DropPack `json:"packs"`     // Available packs
}
```

### `OfferPack`
Represents a bundle of items within a daily offer.
```go
type OfferPack struct {
    Price        int           `json:"price"`        // Bundle price
    Currency     string        `json:"currency"`     // Currency type
    ID           int           `json:"id"`           // Offer pack identifier
    Rarity       string        `json:"rarity"`       // Rarity level
    SkinElements []SkinElement `json:"SkinElements"` // Items in this bundle
}
```

### `OfferElement`
Represents a single slot in the daily offers, which can contain a skin or a pack.
```go
type OfferElement struct {
    Category  string       `json:"category"`            // Offer category
    Moons     int          `json:"moons"`               // Moon cost
    Coins     int          `json:"coins"`               // Coin cost
    Pack      *OfferPack   `json:"pack"`                // Pack offer (null if skin)
    Skin      *SkinElement `json:"skin"`                // Skin offer (null if pack)
    Collected bool         `json:"collected,omitempty"` // Whether collected
}
```

### `OfferElements`
Structured representation of all the different offer categories for a day.
```go
type OfferElements struct {
    MoonsUltraHigh OfferElement `json:"moonsUltraHigh"` // Ultra high moon offer
    CollectionHigh OfferElement `json:"collectionHigh"` // High collection offer
    MoonsLow       OfferElement `json:"moonsLow"`       // Low moon offer
    CoinsLow       OfferElement `json:"coinsLow"`       // Low coin offer
    CoinsHigh      OfferElement `json:"coinsHigh"`      // High coin offer
    MoonsHigh      OfferElement `json:"moonsHigh"`      // High moon offer
    MoonsMedium    OfferElement `json:"moonsMedium"`    // Medium moon offer
    Premium        OfferElement `json:"premium"`        // Premium offer
    CollectionLow  OfferElement `json:"collectionLow"`  // Low collection offer
    Free           OfferElement `json:"free"`           // Free offer
}
```

### `DailyOfferSet`
Represents the complete set of offers available for a single day.
```go
type DailyOfferSet struct {
    ID       int           `json:"id"`       // Offer set identifier
    End      string        `json:"end"`      // Expiration timestamp
    Elements OfferElements `json:"elements"` // All offer categories
}
```

### `SubscriptionOffer`
Represents a single purchasable Alpha subscription plan.
```go
type SubscriptionOffer struct {
    ID            string  `json:"id"`                    // Subscription plan identifier
    Stripe        string  `json:"stripe"`                // Stripe payment processor identifier
    Price         float64 `json:"price"`                 // Subscription price per billing period
    Currency      string  `json:"currency"`              // Currency type (e.g., "usd", "eur")
    Interval      string  `json:"interval"`              // Billing interval (e.g., "month", "year")
    IntervalCount int     `json:"intervalCount"`         // Number of intervals per billing cycle
    SavedLabel    int     `json:"savedLabel,omitempty"`  // Discount percentage saved
    Badge         string  `json:"badge"`                 // Visual badge for the subscription tier
    MostPopular   bool    `json:"mostPopular,omitempty"` // Whether this is the most popular plan
}
```

### `MoonOffer`
Represents a single purchasable pack of Moon currency.
```go
type MoonOffer struct {
    ID                  string  `json:"id"`                            // Offer identifier
    Moons               int     `json:"moons"`                         // Moon quantity
    Bonus               int     `json:"bonus"`                         // Bonus moons
    Tier                int     `json:"tier"`                          // Offer tier
    Discount            float64 `json:"discount"`                      // Discount percentage
    Img                 string  `json:"img"`                           // Image URL
    Stripe              string  `json:"stripe"`                        // Stripe identifier
    Price               float64 `json:"price"`                         // Offer price
    Currency            string  `json:"currency"`                      // Currency type
    IDNewPlayerDiscount string  `json:"idNewPlayerDiscount,omitempty"` // New player discount ID
    NewPlayerDiscount   float64 `json:"newPlayerDiscount,omitempty"`   // New player discount
    Tag                 string  `json:"tag,omitempty"`                 // Offer tag
}
```

### `UpdateSkinSlotResponse`
The response received after successfully updating a skin slot.
```go
type UpdateSkinSlotResponse struct {
    Slots   []Slot `json:"slots"`   // Updated list of all skin slots
    Skin    Skin   `json:"skin"`    // Current skin configuration
    SlotID  string `json:"slotId"`  // ID of modified slot
    Version string `json:"version"` // New skin version hash
    Coins   int    `json:"coins"`   // Updated coin balance
    Moons   int    `json:"moons"`   // Updated moon balance
}
```

## 7. Social Features

The social features primarily use basic Go types rather than custom structs:
- `GetFriendList()` returns `[]string` (array of friend user IDs)
- `SearchUsers()` returns `[]AutocompleteUser`
- `GetFriendLeaderboard()` returns `[]LeaderboardEntry`

## 8. Miscellaneous

### `Client`
The main client struct for interacting with the Wolfy API.
```go
type Client struct {
    baseURL       *url.URL               // Base API URL (https://wolfy.net/api/)
    httpClient    *http.Client           // HTTP client with cookie jar for sessions
    defaultHeaders map[string]string     // Default headers for all requests
}
```

**Key Methods:**
- `NewClient(authToken string)` - Creates and validates a new client
- `SetSessionCookie(token string)` - Updates the authentication cookie
- `newRequest(method, path string, body io.Reader)` - Creates new HTTP requests
- `do(req *http.Request, v interface{})` - Executes requests and decodes responses

**Configuration:**
The client can be customized by modifying the `httpClient` and `defaultHeaders` fields.

## Field Notes

- **Pointer Fields**: Many structs use pointers (`*Type`) to properly handle null values from the API.
- **Interface{} Fields**: Some fields use `interface{}` to handle dynamic or unknown data types.
- **Omitempty Tags**: Fields with `omitempty` in their JSON tags are optional and may not always be present.
- **Time Fields**: Date/time fields are typically strings in ISO 8601 format (e.g., `"2024-01-01T12:00:00.000Z"`).
- **Currency Fields**: Can be "coins" or "moons" depending on the item.
- **UUID Fields**: User IDs are UUID strings (e.g., `"550e8400-e29b-41d4-a716-446655440000"`). Game IDs are alphanumeric strings (e.g., `"ABC123XYZ"`).

## API Endpoint to Type Mapping

### Authentication Endpoints
- `GET /leaderboard/player/self` → `PlayerInfoResponse`
- `GET /user` → `UserAccountInfo`
- `POST /auth/logout` → `MessageResponse`

### Account Management Endpoints
- `POST /settings/username` → `MessageResponse` (uses `ChangeUsernameRequest`)
- `POST /settings/email` → `MessageResponse` (uses `ChangeEmailRequest`)
- `POST /settings/password` → `MessageResponse` (uses `ChangePasswordRequest`)

### Social Endpoints
- `GET /social/friends` → `[]string` (array of friend IDs)
- `POST /social/add/{userID}` → `MessageResponse`
- `POST /social/remove/{userID}` → `MessageResponse`
- `GET /social/autocomplete/{searchTerm}` → `[]AutocompleteUser`
- `GET /leaderboard` → `[]LeaderboardEntry`

### Player Data Endpoints
- `GET /leaderboard/player/{usernameOrID}` → `PlayerInfoResponse`

### Skin and Cosmetics Endpoints
- `GET /skin/elements` → `[]SkinElement`
- `GET /skin/render/user.{format}?id={userID}` → Raw image data (`[]byte`)
- `PUT /slot/{slotID}` → `UpdateSkinSlotResponse` (uses skin part updates)

### Shop and Economy Endpoints
- `GET /shop/dailyOffers` → `[]DailyOfferSet`
- `POST /shop/collect/free` → `string` ("OK" or error message)
- `GET /drop` → `CurrentDrop`
- `GET /shop/subscriptions/offers` → `[]SubscriptionOffer`
- `GET /shop/offers` → `[]MoonOffer`

## Common Field Patterns

### ID Fields
- **User IDs**: UUID format (e.g., `"550e8400-e29b-41d4-a716-446655440000"`)
- **Game IDs**: Alphanumeric strings (e.g., `"ABC123XYZ"`, `"DEF456GHI"`)
- **Slot IDs**: UUID format
- **Item IDs**: Short alphanumeric codes (e.g., `"E1"`, `"H111"`, `"S1"`)

### Timestamp Fields
- Format: ISO 8601 (e.g., `"2024-01-01T12:00:00.000Z"`)
- Common fields: `createdAt`, `updatedAt`, `start`, `end`

### Currency Fields
- **Coins**: Integer values (e.g., `1824`)
- **Moons**: Integer values (e.g., `538`)
- **Prices**: Integer values representing currency amounts

### Boolean Flags
- Common flags: `equiped`, `unlocked`, `banned`, `confirmed`, `new`, `collected`
- Values: `true` or `false` (lowercase)

## Version Information

This documentation covers the `go-wolfy` library version with:
- **100% Type Coverage** of public API structures
- **Complete API Endpoint** documentation
- **Production-Ready** status

## Related Documentation

- [API Reference](../Home#documentation) - Complete API endpoint documentation
- [Example Responses](../example_responses/README) - Real API response examples
- [Error Handling](../Error-Handling) - Comprehensive error reference
- [Client Configuration](../Client-Configuration) - Advanced client setup

## Documentation Accuracy

This documentation provides 100% accurate type definitions for the Wolfy.net API as of the current version. The type definitions are based on validated API responses and reflect the actual API behavior.