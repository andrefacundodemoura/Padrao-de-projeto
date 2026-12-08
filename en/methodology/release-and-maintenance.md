# Infrastructure, Release, and Maintenance

## Infrastructure planning
Map every component and its provider:
- Frontend and backend hosting.
- Database and file storage.
- Authentication, email, messaging, and integrations.
- Domain, DNS, and certificates.
- Monitoring, logs, and backups.

For each service, record its purpose, owner, plan, limits, estimated cost, billing model, and exit alternative.

## Environments
When applicable, separate:
- **Development:** local use and fictional data.
- **Preview/staging:** validation before production.
- **Production:** live environment with restricted access and secrets.

Never copy production credentials or real data into less-protected environments.

## Before deployment
- [ ] Build and tests completed.
- [ ] Environment variables configured with the provider.
- [ ] Domain and HTTPS verified when applicable.
- [ ] Migrations and data changes planned.
- [ ] Access rules reviewed.
- [ ] Logs and monitoring available.
- [ ] Rollback plan understood.
- [ ] Smoke tests prepared for main flows.

## After release
- Confirm the released version matches the expected commit.
- Test login, critical operations, and integrations.
- Check logs, errors, and resource consumption.
- Record date, version, and changes.
- Communicate relevant limitations or interruptions.

## Maintenance
- Monitor availability, failures, and costs.
- Update dependencies and runtimes carefully.
- Back up according to criticality and test restoration.
- Review access and credentials periodically.
- Plan service decommissioning and migrations.
- Preserve compatibility for existing customers and users.
