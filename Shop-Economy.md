## Overview

The Wolfy shop system provides access to daily rotating items, limited-time drops, and premium currency offers. This API allows programmatic interaction with the game's economy features.

## Daily Shop Operations

### Get Daily Offers

**Method:** `GetDailyShopOffers()`

**Purpose:** Retrieves the current daily shop offers including free items, coin purchases, and moon purchases.

**Returns:** `[]DailyOfferSet`

**Response Structure:**
- Array index `[0]` contains today's offers
- Array index `[1]` contains tomorrow's offers (when available)
- Each `DailyOfferSet` contains an `Elements` object with 10 offer categories

**Offer Categories:**
- `Free`: No-cost daily item
- `CoinsHigh` / `CoinsLow`: Coin-purchasable items
- `MoonsUltraHigh` / `MoonsHigh` / `MoonsMedium` / `MoonsLow`: Moon-purchasable items
- `CollectionHigh` / `CollectionLow`: Collection items
- `Premium`: Special bundle offers

### Collect Free Item

**Method:** `CollectDailyItem()`

**Purpose:** Claims the free daily item from the shop.

**Returns:** `string`

**Response Values:**
- `"OK"`: Successful collection
- `"already_collected"`: Item already claimed today
- Other error strings for various failure conditions

## Featured Drops

Limited-time events offering exclusive cosmetic packs with coordinated themes.

### Get Current Drop

**Method:** `GetCurrentDrop()`

**Purpose:** Retrieves the currently active drop event with all available packs.

**Returns:** `*CurrentDrop`

**Key Fields:**
- `ID`: Unique drop identifier
- `Name`: Theme name (e.g., seasonal events)
- `Start` / `End`: Event time window
- `Packs`: Array of available `DropPack` objects

**Example Usage:**
```go
// Get current drop information
drop, err := client.GetCurrentDrop()
if err != nil {
    // Handle error
}

// Access drop properties
currentDropName := drop.Name
```

## Currency & Subscriptions

Methods for accessing premium currency and membership options.

### Get Moon Offers

**Method:** `GetMoonOffers()`

**Purpose:** Retrieves available Moon currency purchase options with pricing and bonuses.

**Returns:** `[]MoonOffer`

**Offer Details:**
- Currency bundles with tiered pricing
- Bonus Moon calculations
- Payment processor integration IDs

### Get Subscription Offers

**Method:** `GetSubscriptionOffers()`

**Purpose:** Retrieves available Alpha subscription plans and pricing.

**Returns:** `[]SubscriptionOffer`

**Subscription Types:**
- Monthly recurring plans
- Annual plans with discounts
- Feature comparisons