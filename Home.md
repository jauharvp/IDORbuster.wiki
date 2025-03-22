IDORbuster wiki!
# Working with Raw HTTP Files in IDORbuster

This guide explains how to use raw HTTP files with IDORbuster to test for IDOR vulnerabilities.

## What are Raw HTTP Files?

Raw HTTP files contain complete HTTP requests exactly as they would be sent to a server. They include the request line, headers, and body (if any).

Example raw HTTP file:
```
POST /api/users/123/profile HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
User-Agent: Mozilla/5.0
Content-Length: 57

{
  "name": "John Doe",
  "email": "john@example.com"
}
```

## How to Capture Raw HTTP Requests

### Method 1: Browser Developer Tools

1. Open your browser's Developer Tools (F12)
2. Go to the Network tab
3. Perform the action you want to capture
4. Right-click on the request → Copy → Copy as cURL
5. Convert the cURL command to raw HTTP format using:
   - Online tools like [[curl-to-raw](https://curlconverter.com/#raw)](https://curlconverter.com/#raw)
   - Command-line tools like `curl -v --trace-ascii /dev/stdout`

### Method 2: Using Proxy Tools

**Burp Suite:**
1. Intercept a request in Proxy
2. Right-click → Copy to file
3. Save with a `.txt` extension

**OWASP ZAP:**
1. Capture a request in the history
2. Right-click → "Export Request"
3. Save as a raw format

## Directory Structure for IDOR Testing

Organize your raw HTTP files in a logical structure:

```
/http_samples/
  ├── user_profile.txt       # Get user profile
  ├── user_orders.txt        # List user orders
  ├── order_details.txt      # Get specific order details
  └── update_profile.txt     # Update user profile
```

## Using IDORbuster with Raw HTTP Files

### Step 1: Set Up Credentials

Create a `credentials.json` file:

```json
{
  "admin": {
    "identifier": "admin@example.com",
    "identifier_field": "email",
    "password": "admin123",
    "device_id": "admin-device-123",
    "endpoint": "/api/login",
    "host": "https://example.com"
  },
  "user": {
    "identifier": "regular@example.com",
    "identifier_field": "email",
    "password": "user123",
    "device_id": "user-device-456",
    "endpoint": "/api/login",
    "host": "https://example.com"
  }
}
```

### Step 2: Authenticate Both User Types

```bash
# Login as admin
./idorbuster original-login admin -c credentials.json

# Login as regular user
./idorbuster impersonation-login user -c credentials.json
```

### Step 3: Run IDOR Test

```bash
./idorbuster idor -d /http_samples -c credentials.json
```

## What Happens Behind the Scenes

1. **Parsing**: IDORbuster reads each raw HTTP file and converts it to JSON format
2. **Token Injection**: Adds authentication tokens to each request
3. **Request Sending**: Sends each request twice - once with admin token, once with user token
4. **Response Analysis**: Compares responses to identify potential IDOR vulnerabilities

## Example Walkthrough

### Initial Raw HTTP File (order_details.txt)

```
GET /api/orders/1337 HTTP/1.1
Host: example.com
Accept: application/json
User-Agent: Mozilla/5.0
```

### Running the IDOR Test

```bash
./idorbuster idor -d /http_samples -c credentials.json
```

### Output

```
Processed 1 HTTP request files
Request #1: GET /api/orders/1337 (headers: 3) - file: /http_samples/order_details.txt
Saved to output/order_details.json

🔍 Making requests with original user token (admin)
R1: output/order_details.json GET https://example.com/api/orders/1337 200 OK 534 output/order_details_orig_response.json

🕵️ Making requests with impersonation user token (user)
R1: output/order_details.json GET https://example.com/api/orders/1337 200 OK 534 output/order_details_idor_response.json

🔍 IDOR Vulnerability Analysis
============================

⚠️ WARNING: Potential IDOR Vulnerability Found
  Endpoint: https://example.com/api/orders/1337
  Original response code: 200
  Impersonation response code: 200
  Original response file: output/order_details_orig_response.json
  Impersonation response file: output/order_details_idor_response.json
  Report saved to: idor_vulnerability_1.json
```

### Vulnerability Report (idor_vulnerability_1.json)

```json
{
  "endpoint": "https://example.com/api/orders/1337",
  "original_user_response": {
    "status_code": 200,
    "status_text": "200 OK",
    "response_file": "output/order_details_orig_response.json"
  },
  "impersonation_user_response": {
    "status_code": 200,
    "status_text": "200 OK",
    "response_file": "output/order_details_idor_response.json"
  },
  "vulnerability_type": "IDOR",
  "severity": "High",
  "description": "Low privileged user can access the same resource as a high privileged user"
}
```

## Tips for Effective Testing

1. **Test various ID formats**: Try sequential IDs, UUIDs, and encoded values
2. **Include all endpoints**: Test all endpoints that access or modify resources
3. **Try different HTTP methods**: GET, POST, PUT, DELETE on the same resource
4. **Include edge cases**: Test access to:
   - Other users' resources
   - Resources that should be restricted
   - Admin-only resources

## Troubleshooting

- **Authentication failures**: Ensure credentials are correct in credentials.json
- **Parsing errors**: Verify raw HTTP files have correct format with headers and body separated by blank line
- **Connection issues**: Check if the target host is accessible

## Best Practices

1. **Ethical testing**: Only test applications you have permission to test
2. **Rate limiting**: Add delays between requests to avoid overloading servers
3. **Responsible disclosure**: Report found vulnerabilities to the application owner
4. **Documentation**: Keep detailed notes of your findings