### Problem
New comments were not appearing in the production app, although they were being added correctly to the database. This issue did not occur in the local development environment.

### Cause
The issue was related to Postgres connection pooling in the production environment.

### Solution
It was resolved by using a non-pooling connection in production. This was achieved by modifying the database configuration to use `POSTGRES_URL_NON_POOLING` instead of `POSTGRES_URL`.

### Lessons Learned
- Differences between development and production environments can cause unexpected behaviors.
- It's important to consider the specifics of database connections in different environments.
- Detailed logging at different layers of the application was crucial in diagnosing and solving the issue.
