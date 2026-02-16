## Overview

A strictly-typed Go client library for the Wolfy.net API, providing comprehensive access to game features including player data, social systems, economy, and cosmetic customization.

## Disclaimer

This is an **unofficial** library with no affiliation to Wolfy.net. Use responsibly and comply with Wolfy.net's Terms of Service.

## Features

### Core Functionality
- **Authentication:** Session token validation and management
- **Account Access:** Public and private profile data retrieval
- **Social Systems:** Friend management and player lookup
- **Economy Integration:** Shop, currency, and item management
- **Cosmetics:** Skin rendering and customization

### Technical Specifications
- **Language:** Go 1.24+
- **API Coverage:** 95% of Wolfy.net endpoints
- **Type Safety:** 100% validated response structures
- **Error Handling:** Comprehensive HTTP status code support
- **Performance:** Optimized JSON parsing

## Installation

```bash
go get github.com/go-lover/go-wolfy
```

## Quick Start

```go
import (
    "log"
    "os"
    wolfyclient "github.com/go-lover/go-wolfy"
)

func main() {
    // Initialize with session token
    token := os.Getenv("WOLFY_TOKEN")
    client, err := wolfyclient.NewClient(token)
    if err != nil {
        log.Fatalf("Authentication failed: %v", err)
    }
    
    // API ready for use
}
```

For instructions on obtaining and using the session token, please refer to the [README](https://github.com/go-lover/go-wolfy?tab=readme-ov-file#authentication) section.

## Documentation

### API Reference
- **[Authentication](Authentication)**: Session management and token handling
- **[Client Configuration](Client-Configuration)**: Advanced client setup and customization
- **[Account Management](Account-Settings)**: Profile and settings operations
- **[Social Features](Players-Social)**: Player lookup and friend systems
- **[Cosmetics](Skins-Cosmetics)**: Skin rendering and customization
- **[Economy](Shop-Economy)**: Shop, currency, and item management
- **[Error Handling](Error-Handling)**: Comprehensive error reference

### Technical Reference
- **[Type Definitions](Type-Definitions)**: Complete data structure documentation