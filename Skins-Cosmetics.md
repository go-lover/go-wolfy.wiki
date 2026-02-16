## Overview

Methods for managing visual customization, including skin rendering, cosmetic inventory, and appearance modifications within the Wolfy game.

## Skin Rendering

### Get User Skin

**Method:** `GetUserSkin(userID, format, profile, size string)`

**Purpose:** Downloads a render of any user's current equipped skin as raw image data.

**Parameters:**
- `userID`: Target player's unique UUID
- `format`: Image format (`SkinFormatPNG` or `SkinFormatSVG`)
- `profile`: View angle (`SkinProfileFull`, `SkinProfileCenter`, `SkinProfileRight`)
- `size`: Resolution (`SkinSizeDefault`, `SkinSizeLarge`, `SkinSizeSmall` - PNG only)

**Returns:** `[]byte` (raw image data)

**Example Usage:**
```go
// Download a player's skin image
userID := "player-uuid-here"
imgData, err := client.GetUserSkin(
    userID,
    wolfyclient.SkinFormatPNG,
    wolfyclient.SkinProfileFull,
    wolfyclient.SkinSizeLarge,
)
if err != nil {
    // Handle error
}

// imgData contains PNG image bytes
```

## Appearance Customization

You can programmatically change the items equipped on your character. This is done by updating a specific **Skin Slot**.

### UpdateSkinSlot

Updates the configuration of a specific skin slot.

**Function Signature:**
```go
func (c *Client) UpdateSkinSlot(slotID string, updates map[string]SkinPart) (*UpdateSkinSlotResponse, error)
```

**Prerequisites:**
To use this, you first need the **Slot ID** of the slot you want to change. You can find this by calling `GetAccountDetails()` and iterating through the `Slots` list to find the one where `Equiped == true`.

**Parameters:**
*   `slotID`: The UUID of the specific slot to modify.
*   `updates`: A map where the key is the body part (e.g., `"shoes"`, `"top"`, `"hair"`) and the value is a `SkinPart` struct containing the Item ID and Color index.

**Example: Changing Shoes**
```go
// Step 1: Find the active slot ID
account, _ := client.GetAccountDetails()
var activeSlotID string
for _, slot := range account.Slots {
    if slot.Equiped {
        activeSlotID = slot.ID
        break
    }
}

// Step 2: Define the changes
// Change shoes to item "S1" (Basic Shoes) with Color index 0
changes := map[string]wolfyclient.SkinPart{
    "shoes": {ID: "S1", Color: 0},
}

// Step 3: Send the update
resp, err := client.UpdateSkinSlot(activeSlotID, changes)
if err != nil {
    log.Fatal(err)
}

fmt.Println("Skin updated! New version:", resp.Version)
```

## Item Catalog

### GetSkinCatalog

Retrieves the master catalog of **all** cosmetic items in the game. This includes every hat, hair, shirt, and pet available, along with their rarity, price, and ID.

**Function Signature:**
```go
func (c *Client) GetSkinCatalog() ([]SkinElement, error)
```

**Use Case:**
This is essential for finding the **Item IDs** (e.g., "H42", "T10") needed for `UpdateSkinSlot`.

**Example: Finding Legendary Items**
```go
catalog, err := client.GetSkinCatalog()
if err != nil {
    log.Fatal(err)
}

fmt.Printf("Loaded %d total items.\n", len(catalog))

for _, item := range catalog {
    if item.Rarity == "legendary" {
        fmt.Printf("[Legendary] %s (ID: %s)\n", item.Name, item.ID)
    }
}
```