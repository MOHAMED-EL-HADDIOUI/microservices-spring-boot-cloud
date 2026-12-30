# Runtime configuration

The Spring Boot services read these values from the process environment. Spring Boot does not load a plain `.env` file by itself. Copy `.env.example` as a reference, then set the variables in your shell, IDE run configuration, or deployment secret store.

Required variables:
- `DB_USER`: a dedicated database application account (not `root`).
- `DB_PASSWORD`: that account's password.
- `OKTA_OAUTH2_CLIENT_SECRET`: the client secret for your Okta application.

PowerShell example:
```powershell
$env:DB_USER = "microservices_app"
$env:DB_PASSWORD = "<your-database-password>"
$env:OKTA_OAUTH2_CLIENT_SECRET = "<your-okta-client-secret>"
```

Never commit a real `.env` file or put credentials in source code. Rotate any previously exposed Okta/database credentials.
