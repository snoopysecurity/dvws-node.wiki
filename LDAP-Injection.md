# Exploiting LDAP Injection

This guide demonstrates how to exploit the LDAP Injection vulnerability in the User Search feature.

## Vulnerability Overview

The application simulates an LDAP-based user search endpoint (`/api/v2/users/ldap-search`). The backend constructs an LDAP filter string by directly concatenating the user input without sanitization:

```javascript
const filter = "(uid=" + user + ")";
```

This allows an attacker to inject LDAP filter operators (like `*`, `)`, `(`) to alter the query logic, bypass access controls, or retrieve information about other users.

## Attack Scenario

An attacker wants to enumerate all users in the directory or extract attributes of a specific user (like "admin") even if they don't know the exact username.

### Target Endpoint
- **URL**: `/api/v2/users/ldap-search`
- **Method**: GET
- **Parameter**: `user`

## Exploit 1: Wildcard Injection (Enumerate All)

The `*` character in LDAP acts as a wildcard. By injecting it, we can search for "all users".

### Payload
```
*
```

### Steps
1.  Send a GET request:
    `http://dvws.local/api/v2/users/ldap-search?user=*`
2.  **Result**: The application returns a list of all users (e.g., "admin", "guest", "manager") because the filter becomes `(uid=*)`.

## Exploit 2: Attribute/Logic Injection

This attack attempts to inject additional conditions into the filter to verify attributes or bypass checks.

### Payload
```
admin)(objectClass=*
```

### Steps
1.  Send a GET request:
    `http://dvws.local/api/v2/users/ldap-search?user=admin)(objectClass=*`
2.  **Logic**:
    -   The code constructs: `(uid=` + `admin)(objectClass=*)` + `)`
    -   Resulting Filter: `(uid=admin)(objectClass=*)`
    -   (Note: The trailing `)` from the code is ignored or treated as part of the structure depending on LDAP server, or balanced if we inject open parenthesis).
3.  **Result**: The application returns the "admin" user object, but critically, it reveals **hidden attributes** (like `email`, `guid`, `description`) that are not normally visible in a standard search.

## Impact
-   **Information Disclosure**: Attackers can enumerate users and extract sensitive internal attributes (GUIDs, emails, notes).
-   **Authentication Bypass**: In some scenarios (not this one), injecting `)(|` could bypass login checks.
-   **Logic Manipulation**: Altering the query logic to access unauthorized records.

## Remediation

To prevent LDAP Injection, all user input used in LDAP filters must be properly escaped (e.g., encoding `(` as `\28`, `)` as `\29`, `*` as `\2a`, etc.) using a library designed for LDAP encoding.
