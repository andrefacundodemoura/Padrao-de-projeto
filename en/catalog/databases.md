# Databases and Data Services

## SQLite
**Type:** embedded relational database.  
**Typical use:** local applications, tools, prototypes, and systems where a database file is appropriate.  
**Strengths:** easy to distribute, no separate server, and SQL compatibility.  
**Limitations to evaluate:** write concurrency, disk storage, backups, sharing between instances, and hosting environment.  
**Decision:** do not choose automatically for distributed applications or multiple instances writing to the same file.

## Firebase
**Type:** managed application-services platform.  
**Typical use:** authentication, document database, storage, and other integrated services.  
**Strengths:** service integration and managed infrastructure.  
**Limitations to evaluate:** usage-based costs, limits, security rules, query-driven data modeling, and vendor dependency.

## Cloud Firestore
**Type:** Firebase NoSQL document database.  
**Typical use:** data organized into collections and documents, and applications benefiting from SDKs and managed features.  
**Care points:** model queries in advance, plan indexes, control reads/writes, structure rules, and prevent cross-user data exposure.

## Firebase Authentication
**Type:** authentication service.  
**Typical use:** registration, login, and identity management.  
**Important:** authentication alone does not define data-access permissions. Combine it with security rules and backend authorization.

## When to consider another database
Consider PostgreSQL, MySQL, or another solution when relational requirements, transactions, queries, scale, portability, or operations indicate an advantage. Record costs, hosting, backups, migration, and maintenance implications.
