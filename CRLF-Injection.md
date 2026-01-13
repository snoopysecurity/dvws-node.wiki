
### Details


- __Scenario__: An admin page (`/admin.html`) allows viewing recent system login activity.

- __Vulnerability__: The login process logs the `username` directly into the system logs without sanitization. An attacker can inject CRLF characters (`%0d%0a` or `\n`) into their username during a login attempt.

- __Impact__: This allows __Log Forgery/Pollution__. The attacker can inject fake log entries (e.g., "User 'admin' logged in successfully") that appear as legitimate, separate lines in the admin log viewer, potentially covering their tracks or confusing administrators.
