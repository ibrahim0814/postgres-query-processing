# PostgreSQL Query Processing Documentation

## Overview

This repository contains documentation about PostgreSQL's internal query processing architecture, converted from the original PDF presentation "Inside PostgreSQL: How a Query Is Processed" by Peter, a PostgreSQL contributor since 1999.

## Contents

### 📄 Main Documentation

- **[postgresql-query-processing.md](postgresql-query-processing.md)** - Complete walkthrough of how PostgreSQL processes SQL queries from client to server

## What You'll Learn

This documentation provides an in-depth look at PostgreSQL's internal architecture, covering:

### 🔧 Core Components

1. **Client-Side Architecture**
   - psql command-line tool
   - libpq client library
   - Frontend/backend protocol

2. **Query Processing Pipeline**
   - Parsing and lexical analysis
   - Parse analysis and semantic checks
   - Query rewriting (views & rules)
   - Planning/optimization
   - Query execution

3. **Storage & Access Methods**
   - Heap and index access methods
   - Shared buffer cache
   - Page structure and data organization

4. **MVCC & Concurrency**
   - Multi-version concurrency control
   - Tuple versioning
   - Vacuum process

5. **Durability & Recovery**
   - Write-Ahead Logging (WAL)
   - Crash recovery mechanisms
   - Replication foundations

## Key Takeaways

- **Performance Debugging**: Understanding the query planner and using EXPLAIN/EXPLAIN ANALYZE effectively
- **Storage Internals**: How data is physically stored and accessed
- **Protocol Understanding**: How clients communicate with the PostgreSQL server
- **Extension Points**: Where and how PostgreSQL can be extended

## Tools Mentioned

- `EXPLAIN` / `EXPLAIN ANALYZE` - Query plan analysis
- `tcpdump` / `Wireshark` - Protocol debugging
- `pg_filedump` - Low-level page inspection
- System catalogs (`pg_class`, `pg_type`, `pg_proc`, etc.)

## Target Audience

This documentation is ideal for:
- Database administrators wanting to understand PostgreSQL internals
- Developers optimizing database performance
- Anyone interested in database system architecture
- PostgreSQL contributors or extension developers

## Additional Resources

For further learning:
- PostgreSQL official documentation: https://www.postgresql.org/docs/
- PostgreSQL source code: https://git.postgresql.org/
- PostgreSQL wiki: https://wiki.postgresql.org/

## Contributing

Feel free to submit issues or pull requests if you find errors or have suggestions for improvements.

## License

This documentation is based on public PostgreSQL talks and presentations. PostgreSQL itself is released under the PostgreSQL License, a liberal open-source license.

---

*Note: This repository contains converted documentation from a PostgreSQL presentation. For the most current and official PostgreSQL documentation, please refer to the official PostgreSQL website.*
