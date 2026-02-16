## Overview

The go-wolfy library uses session token authentication to interact with the Wolfy.net API. This approach provides secure access while avoiding CAPTCHA limitations.

## Session Token Authentication

### Token Retrieval Process

1. **Browser Login:** Authenticate via Wolfy.net web interface
2. **Developer Tools:** Access browser developer tools (F12)
3. **Cookie Extraction:** Locate and copy the `wolfy` session cookie
4. **Token Format:** String beginning with `s%3A` followed by UUID and signature

### Setting the Environment Variable

To set the `WOLFY_TOKEN` environment variable, use the following commands for your operating system:

#### Windows
1. Open Command Prompt as Administrator.
2. Run the following command to set the environment variable:
   ```cmd
   setx WOLFY_TOKEN "your_session_token_here"
   ```
3. To make the variable available in the current session, run:
   ```cmd
   set WOLFY_TOKEN=your_session_token_here
   ```

#### macOS and Linux
1. Open a terminal window.
2. Run the following command to set the environment variable:
   ```sh
   export WOLFY_TOKEN="your_session_token_here"
   ```
3. To make the variable persistent, add the above line to your shell configuration file (e.g., `.bashrc`, `.zshrc`, or `.profile`).

**Note:** Replace `your_session_token_here` with the actual session token you copied from the browser.

### Security Best Practices

- **Environment Variables:** Store tokens in `WOLFY_TOKEN` environment variable
- **Never Hardcode:** Avoid committing tokens to source control
- **Token Protection:** Treat tokens with same security as passwords
- **Scope Limitation:** Use least-privilege tokens when possible

### Client Initialization

**Method:** `NewClient(token string)`

**Features:**
- Automatic token validation via `GetSelfInfo` API call
- Immediate error feedback for invalid/expired tokens
- Prevents execution with broken sessions

**Example:**
```go
import (
    "log"
    "os"
    wolfyclient "github.com/go-lover/go-wolfy"
)

func main() {
    // Load token from environment variable
    token := os.Getenv("WOLFY_TOKEN")
    if token == "" {
        log.Fatal("WOLFY_TOKEN environment variable required")
    }

    // Initialize client with automatic validation
    client, err := wolfyclient.NewClient(token)
    if err != nil {
        log.Fatalf("Authentication failed: %v", err)
    }
    
    // Client ready for API calls
}
```

### Security Best Practices

- **Environment Variables:** Store tokens in `WOLFY_TOKEN` environment variable
- **Never Hardcode:** Avoid committing tokens to source control
- **Token Protection:** Treat tokens with same security as passwords
- **Scope Limitation:** Use least-privilege tokens when possible

## Session Management

### Token Lifecycle

- **Validation:** Automatic validation on client creation
- **Expiration:** Tokens invalidated by manual logout or inactivity
- **Renewal:** Requires fresh browser authentication
- **Error Handling:** `401 Unauthorized` indicates expired token

### Programmatic Logout

**Method:** `Logout()`

**Purpose:** Server-side session invalidation for security

**Use Case:** Shared environments requiring session cleanup

**Example:**
```go
// Terminate current session
response, err := client.Logout()
if err != nil {
    log.Printf("Logout error: %v", err)
}
```