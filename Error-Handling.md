## Overview

The go-wolfy library follows standard Go error handling patterns, returning `(value, error)` tuples from API methods. Proper error handling ensures robust application behavior.

## Error Categories

### Authentication Errors

**Error Code:** `401 Unauthorized`

**Common Causes:**
- Invalid or expired session token
- Incorrect token format
- Manual logout from another session
- Session timeout due to inactivity

**Resolution:**
```go
// Handle authentication errors
if err != nil && strings.Contains(err.Error(), "401") {
    // Retrieve fresh token from browser
    // Reinitialize client with new token
}
```

### Resource Not Found

**Error Code:** `404 Not Found`

**Common Causes:**
- Non-existent username or user ID
- Incorrect parameter formatting
- Case sensitivity issues
- Deleted or banned accounts

**Validation:**
```go
// Verify username existence before operations
user, err := client.GetPlayerInfo("username")
if err != nil {
    if strings.Contains(err.Error(), "404") {
        // Handle non-existent user
    }
}
```

### Rate Limiting

**Error Code:** `429 Too Many Requests`

**Prevention:**
```go
// Implement rate limiting in loops
for _, item := range items {
    // Make API call
    
    // Respectful delay
    time.Sleep(500 * time.Millisecond)
}
```

**Recovery:**
- Implement exponential backoff
- Add jitter to avoid thundering herd
- Cache responses when appropriate

### Permission Denied

**Error Code:** `403 Forbidden`

**Common Causes:**
- Attempting to modify other players' data
- Insufficient account privileges
- Restricted API endpoints
- Temporary account limitations

### Server Errors

**Error Codes:** `500`, `502`, `503`, `504`

**Handling Strategy:**
- Implement retry logic with exponential backoff
- Monitor error rates
- Provide user-friendly messages
- Log detailed error information

### Data Format Errors

**Symptoms:** JSON parsing failures, invalid character errors

**Root Causes:**
- API response format changes
- Network corruption
- Server-side errors returning HTML
- Version mismatches

**Mitigation:**
```go
// Defensive error handling
data, err := client.SomeMethod()
if err != nil {
    if isJSONError(err) {
        // Fallback behavior
    }
}
```

## Best Practices

### Error Handling Pattern

```go
// Recommended error handling structure
result, err := client.APICall()
if err != nil {
    // Categorize error
    if isHTTPError(err, 401) {
        // Authentication failure
    } else if isHTTPError(err, 404) {
        // Resource not found
    } else {
        // Unexpected error
    }
    return
}

// Safe to use result
```

### Error Classification

```go
// Helper function for error classification
func isHTTPError(err error, code int) bool {
    return strings.Contains(err.Error(), strconv.Itoa(code))
}
```

### Robust API Usage

- **Validation:** Check parameters before API calls
- **Fallbacks:** Implement graceful degradation
- **Logging:** Record errors for debugging
- **Monitoring:** Track error rates and patterns
- **Documentation:** Provide clear user feedback

## HTTP Status Code Reference

| **Code** | **Meaning** | **Action** |
|----------|------------|-------------|
| `200` | Success | Process response |
| `400` | Bad Request | Validate parameters |
| `401` | Unauthorized | Reauthenticate |
| `403` | Forbidden | Check permissions |
| `404` | Not Found | Verify resource |
| `429` | Too Many Requests | Implement delay |
| `500` | Server Error | Retry with backoff |