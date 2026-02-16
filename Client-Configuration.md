## Overview

The go-wolfy client provides configuration options for customizing API behavior, headers, and request handling.

## Default Configuration

### Default Headers

The client automatically sets these headers for all requests:

```go
map[string]string{
    "User-Agent": "Mozilla/5.0 (X11; Linux x86_64; rv:142.0) Gecko/20100101 Firefox/142.0",
    "Referer":    "https://wolfy.net/fr/shop",
}
```

### Customizing Headers

You can modify default headers by accessing the client's `defaultHeaders` map:

```go
// Add custom header
client.defaultHeaders["X-Custom-Header"] = "custom-value"

// Modify existing header
client.defaultHeaders["Referer"] = "https://wolfy.net/fr/play"
```

## Advanced Configuration

### HTTP Client Customization

For advanced use cases, you can customize the underlying HTTP client:

```go
// Create custom HTTP client with timeout
customHTTPClient := &http.Client{
    Timeout: 30 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        10,
        IdleConnTimeout:     30 * time.Second,
        DisableCompression: true,
    },
}

// Create wolfy client with custom HTTP client
client := &Client{
    baseURL:     apiBaseURL,
    httpClient:  customHTTPClient,
    defaultHeaders: map[string]string{
        "User-Agent": "MyCustomApp/1.0",
        "Referer":    "https://myapp.com",
    },
}
```

### Request Timeouts

Configure timeouts for different types of requests:

```go
// Short timeout for simple requests
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

req, _ := client.newRequestWithContext(ctx, "GET", "/user", nil)
```

## Performance Optimization

### Connection Pooling

The client uses HTTP connection pooling by default. For high-volume applications:

```go
// Configure connection pool settings
transport := &http.Transport{
    MaxIdleConns:        100,
    MaxIdleConnsPerHost: 10,
    IdleConnTimeout:     90 * time.Second,
}

client.httpClient.Transport = transport
```

### Rate Limiting

Implement rate limiting to avoid hitting API limits:

```go
// Simple rate limiter using time.Sleep
for _, username := range usernames {
    player, err := client.GetPlayerInfo(username)
    if err != nil {
        // Handle error
    }
    // Process player data
    
    // Respectful delay between requests
    time.Sleep(200 * time.Millisecond)
}
```

## Error Handling Configuration

### Custom Error Parsing

Extend error handling for specific API responses:

```go
// Custom error type
type APIError struct {
    StatusCode int
    Message    string
    ErrorCode  string
}

// Custom error parsing
func parseAPIError(resp *http.Response) error {
    var errorResponse struct {
        Error   string `json:"error"`
        Code    string `json:"code"`
        Message string `json:"message"`
    }
    
    if err := json.NewDecoder(resp.Body).Decode(&errorResponse); err == nil {
        return APIError{
            StatusCode: resp.StatusCode,
            Message:    errorResponse.Message,
            ErrorCode:  errorResponse.Code,
        }
    }
    
    return fmt.Errorf("api error: %s", resp.Status)
}
```

## Security Configuration

### Session Management

For applications requiring frequent token rotation:

```go
// Token refresh function
func refreshTokenIfNeeded(client *Client) error {
    // Check if token is about to expire
    // Implement your token refresh logic here
    
    // Set new token
    newToken := getFreshToken()
    client.SetSessionCookie(newToken)
    
    return nil
}
```

### Secure Header Configuration

Enhance security with additional headers:

```go
// Add security headers
client.defaultHeaders["X-Requested-With"] = "XMLHttpRequest"
client.defaultHeaders["X-CSRF-Token"] = getCSRFToken()
```

## Debugging and Logging

### Request Logging

Add request logging for debugging:

```go
// Wrap the HTTP client to log requests
loggingTransport := &LoggingTransport{
    Transport: client.httpClient.Transport,
}
client.httpClient.Transport = loggingTransport

type LoggingTransport struct {
    Transport http.RoundTripper
}

func (t *LoggingTransport) RoundTrip(req *http.Request) (*http.Response, error) {
    log.Printf("Request: %s %s", req.Method, req.URL)
    for key, values := range req.Header {
        log.Printf("Header: %s: %s", key, values)
    }
    
    resp, err := t.Transport.RoundTrip(req)
    if err != nil {
        return nil, err
    }
    
    log.Printf("Response: %s", resp.Status)
    return resp, nil
}
```

### Response Caching

Implement response caching for better performance:

```go
// Simple in-memory cache
var responseCache = make(map[string]*http.Response)

func getCachedResponse(req *http.Request) (*http.Response, bool) {
    cacheKey := req.Method + " " + req.URL.String()
    if cachedResp, exists := responseCache[cacheKey]; exists {
        return cachedResp, true
    }
    return nil, false
}

func setCachedResponse(req *http.Request, resp *http.Response) {
    cacheKey := req.Method + " " + req.URL.String()
    responseCache[cacheKey] = resp
}
```

## Best Practices

### Configuration Recommendations

1. **Use Environment Variables**: Store sensitive configuration in environment variables
2. **Implement Retry Logic**: For transient failures and network issues
3. **Monitor Performance**: Track request latency and error rates
4. **Validate Inputs**: Always validate parameters before making API calls
5. **Handle Rate Limits**: Implement exponential backoff for rate-limited requests

### Production Configuration Example

```go
// Production-ready client configuration
func createProductionClient() (*Client, error) {
    // Load configuration from environment
    token := os.Getenv("WOLFY_TOKEN")
    if token == "" {
        return nil, fmt.Errorf("WOLFY_TOKEN environment variable required")
    }
    
    // Create custom HTTP client
    transport := &http.Transport{
        MaxIdleConns:        50,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     60 * time.Second,
        TLSHandshakeTimeout: 10 * time.Second,
    }
    
    httpClient := &http.Client{
        Timeout:   30 * time.Second,
        Transport: transport,
    }
    
    // Create and configure client
    apiBaseURL, _ := url.Parse(baseURL)
    client := &Client{
        baseURL:    apiBaseURL,
        httpClient: httpClient,
        defaultHeaders: map[string]string{
            "User-Agent": "MyApp/1.0 (+https://myapp.com)",
            "Referer":    "https://myapp.com",
            "Accept":     "application/json",
        },
    }
    
    client.SetSessionCookie(token)
    
    // Validate token
    _, err := client.GetSelfInfo()
    if err != nil {
        return nil, fmt.Errorf("token validation failed: %w", err)
    }
    
    return client, nil
}
```