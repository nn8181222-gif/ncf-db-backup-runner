# NCF database backup runner

Public repo that only holds the GitHub Actions workflow (public repos get free Actions minutes).
No data, no credentials, and no connection strings beyond the host/user already known.

- Dumps the public schema of the company Postgres, encrypts it (AES-256, PBKDF2 600k), restores it into a
  scratch database to prove it is readable, then commits the encrypted file to the private repo `ncf-backup`.
- Secrets live in this repo's Actions secrets: NCF_DB_PASSWORD, BACKUP_PASSPHRASE, BACKUP_REPO_TOKEN.
- Runs nightly at 01:17 UTC, and on demand.
