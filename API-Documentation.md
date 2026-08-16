# API Documentation

TestLink Upgraded provides comprehensive APIs for programmatic access to test management functionality.

## Overview

TestLink offers three API versions:
- **REST API v3** (Latest, recommended)
- **REST API v2** (Legacy)
- **REST API v1** (Legacy)
- **XMLRPC API v1** (Legacy)

---

## REST API v3 (Recommended)

### Base URL
```
https://your-testlink-instance/api/rest/v3
```

### Authentication

All REST API v3 requests require authentication. Supports:
- **Bearer Token** (Recommended)
- **Basic Auth** (User/Password)

#### Bearer Token Authentication
```bash
curl -H "Authorization: Bearer YOUR_API_TOKEN" \
  https://your-testlink-instance/api/rest/v3/whoami
```

#### Basic Authentication
```bash
curl -u username:password \
  https://your-testlink-instance/api/rest/v3/whoami
```

### Core Endpoints

#### Authentication & User Info
- **GET /whoami** - Get current user information
- **POST /login** - Authenticate and get token
- **POST /logout** - Revoke current session

#### Projects
- **GET /projects** - List all test projects
- **GET /projects/{id}** - Get project details
- **POST /projects** - Create new test project
- **PUT /projects/{id}** - Update project
- **DELETE /projects/{id}** - Delete project

#### Test Cases
- **GET /projects/{id}/testcases** - List test cases in project
- **GET /testcases/{id}** - Get test case details
- **POST /testcases** - Create test case
- **PUT /testcases/{id}** - Update test case
- **DELETE /testcases/{id}** - Delete test case

#### Test Plans
- **GET /projects/{id}/plans** - List test plans
- **GET /plans/{id}** - Get plan details
- **POST /plans** - Create test plan
- **PUT /plans/{id}** - Update plan
- **DELETE /plans/{id}** - Delete plan

#### Test Execution
- **POST /execution/create** - Record test execution result
- **GET /execution/{id}** - Get execution details
- **GET /execution/history** - Get execution history

#### Builds
- **GET /projects/{id}/builds** - List builds
- **POST /builds** - Create build
- **PUT /builds/{id}** - Update build

#### Requirements
- **GET /requirements** - List requirements
- **GET /requirements/{id}** - Get requirement details
- **POST /requirements** - Create requirement
- **PUT /requirements/{id}** - Update requirement

#### Keywords
- **GET /keywords** - List keywords
- **POST /keywords** - Create keyword
- **DELETE /keywords/{id}** - Delete keyword

### Request/Response Format

#### Request Headers
```
Content-Type: application/json
Authorization: Bearer TOKEN
```

#### Response Format
```json
{
  "status": "success|error",
  "data": { ... },
  "message": "Status message",
  "code": 200
}
```

### Example: Create Test Case

Request:
```bash
curl -X POST https://your-testlink-instance/api/rest/v3/testcases \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Login Test",
    "project_id": 1,
    "suite_id": 5,
    "description": "Test user login functionality",
    "steps": [
      {
        "actions": "Navigate to login page",
        "expected_results": "Login form is displayed"
      }
    ]
  }'
```

Response:
```json
{
  "status": "success",
  "data": {
    "id": 123,
    "name": "Login Test",
    "external_id": "TC-001",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

### Example: Record Test Execution

Request:
```bash
curl -X POST https://your-testlink-instance/api/rest/v3/execution/create \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "testcase_id": 123,
    "plan_id": 45,
    "build_id": 10,
    "platform_id": 2,
    "status": "passed",
    "notes": "Test executed successfully",
    "duration": 120
  }'
```

Response:
```json
{
  "status": "success",
  "data": {
    "execution_id": 456,
    "testcase_id": 123,
    "status": "passed",
    "executed_at": "2024-01-15T11:00:00Z"
  }
}
```

---

## XMLRPC API v1

### Base URL
```
https://your-testlink-instance/lib/api/xmlrpc/v1/xmlrpc.php
```

### Authentication

XMLRPC uses method-level authentication parameters via devKey.

### Common Methods

- **tl.whoami** - Get current user
- **tl.getProjects** - List test projects
- **tl.getTestCasesForTestPlan** - Get test cases in plan
- **tl.reportTCResult** - Record test result
- **tl.createTestCase** - Create test case
- **tl.createTestPlan** - Create test plan
- **tl.createBuild** - Create build
- **tl.getBuilds** - List builds

---

## REST API v2 & v1 (Legacy)

### Base URLs
- **v2**: https://your-testlink-instance/api/rest/v2
- **v1**: https://your-testlink-instance/api/rest/v1

These versions are maintained for backward compatibility but should not be used for new integrations. Migrate to v3.

---

## API Token Management

### Generate API Token
1. Login to TestLink
2. Go to: Admin → User Management
3. Select user → API Token section
4. Generate new token
5. Copy and store securely

### Token Security
- Treat tokens like passwords
- Rotate tokens regularly
- Use HTTPS only
- Implement token expiration policy
- Revoke unused tokens

---

## Error Handling

### HTTP Status Codes
- **200** - Success
- **201** - Created
- **400** - Bad Request
- **401** - Unauthorized
- **403** - Forbidden
- **404** - Not Found
- **500** - Server Error

---

## Best Practices

1. **Use REST API v3** - Latest, most stable version
2. **Bearer Token Auth** - More secure than Basic Auth
3. **Error Handling** - Always check response status
4. **Pagination** - Use limit/offset for large results
5. **Caching** - Cache static data
6. **Rate Limiting** - Implement client-side throttling
7. **HTTPS Only** - Never use HTTP for API calls
8. **Logging** - Log all API interactions for debugging

---

## Support & Resources

- GitHub Issues: https://github.com/sebiboga/testlink-upgraded/issues
- Code Examples: lib/api/xmlrpc/v1/poc/
