# Security

Security is a requirement from the design stage, not a final task.

## Minimum checklist
- [ ] Secrets and credentials are stored in environment variables or a secrets manager.
- [ ] Real environment files are ignored by Git; only examples without secret values are committed.
- [ ] Access follows the principle of least privilege.
- [ ] Authorization is enforced on the server/database, not merely by hiding interface buttons.
- [ ] Inputs are validated and outputs are handled safely.
- [ ] Database and storage rules have been reviewed.
- [ ] Dependencies are necessary and come from trusted sources.
- [ ] Logs do not expose passwords, tokens, or unnecessary personal data.
- [ ] Account recovery and deletion flows have been considered.
- [ ] Backup and restoration have been evaluated.
- [ ] Customer data is not used in tests or demonstrations without appropriate authorization and protection.

## Multi-user applications
- Ensure data isolation by user, organization, or role.
- Test attempts to access records belonging to another account.
- Validate permissions for every read, write, edit, and delete operation.
- Define administrative roles explicitly and log critical actions when necessary.

## Release and incidents
- Separate development and production environments.
- Restrict access to dashboards and credentials.
- Update dependencies with review and testing.
- Define how to revoke keys, respond to incidents, and restore service.
- Never publish confidential information in READMEs, issues, screenshots, or logs.
