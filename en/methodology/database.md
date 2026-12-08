# Database, Authentication, and Authorization

Not every project needs a database or login. The decision must follow the requirements and be documented, including when the choice is not to use these resources.

## Storage selection
Evaluate:
- Data structure and relationships between entities.
- Transaction and consistency requirements.
- Queries, filters, reports, and expected volume.
- Concurrency, synchronization, and offline use.
- Backup, restoration, retention, and export.
- Cost, limits, operations, and vendor lock-in.

### Initial guidance
- **SQLite:** local, embedded, prototype, and small-to-medium applications where a database file and low operational complexity are appropriate. Evaluate concurrency, backups, and hosting before using it in a distributed environment.
- **Firebase/Cloud Firestore:** applications that benefit from a managed document database, synchronization, and Firebase ecosystem integration. Model queries and access rules before implementation; monitor per-operation costs and limits.
- **Other databases:** choose when relational requirements, scale, reporting, transactions, or operations justify it. Record the decision in the technical document.

## Data modeling
- Identify entities, attributes, identifiers, and relationships.
- Define validation, constraints, indexes, and deletion rules.
- Avoid unnecessary duplication and data without a purpose.
- Plan migrations and backward compatibility.
- Separate test data from real data.

## Authentication vs. authorization
- **Authentication:** verifies who the user is.
- **Authorization:** defines what that user is allowed to do.

Firebase Authentication is an authentication option; it does not replace authorization rules in the backend or database. Apply least privilege and validate permissions on every protected operation.

## Lifecycle and privacy
- Collect only necessary data.
- Define purpose, access, retention, and deletion.
- Protect personal and sensitive data.
- Plan secure export and deletion.
- Never place administrative credentials or private keys in the frontend or repository.
