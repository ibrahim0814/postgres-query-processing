Summary — Inside PostgreSQL: How a Query Is Processed
Speaker: Peter (Postgres contributor since 1999)
This talk walks through the lifecycle of a SQL query in PostgreSQL — from the
client typing a command to the server returning rows — and explains the main
subsystems, data structures, and code paths involved. The goal is to demystify
what happens “under the hood,” so you can better understand performance,
debugging, and where to look in the source.
Below is a structured walkthrough of the most important points.

1. Client side and protocol
● Typical client: psql (the command-line tool). psql itself contains no SQL
knowledge — it sends a string to the server.
● libpq: the C client library that apps (including psql) use. It abstracts
network sockets and implements the frontend/backend protocol.
● Protocol: a custom PostgreSQL frontend/backend protocol (single-letter
message types like ‘Q’ for simple query). Steps:
○ Handshake and authentication
○ Client sends query (Q)
○ Server replies with description of tuples (row description), data rows,
and a status/ready message
○ Client may send more queries or terminate (X)
● Alternatives exist (JDBC, other drivers). Drivers implement the same
protocol; you don’t have to use libpq.
Tools:
● You can inspect the wire protocol using tcpdump/wireshark (Wireshark
has a Postgres dissector).

2. Parsing and lexical analysis
● PostgreSQL uses standard parsing tools (historically flex/bison; newer
versions use lex/yacc-style tools).
● The lexer tokenizes the SQL string (keywords, identifiers, literals,
punctuation).
● The parser builds a parse tree (AST) that may include one or multiple
statements if the input had many.

3. Parse analysis and semantic checks
● After parsing, the parse tree is analyzed:
○ Resolve table and column names using system catalogs (pg_class,

---

○
pg_type, pg_proc, etc.).
○ Check types, validity of references, function/operator resolution, and
type coercions.
○ Ensure permissions, castability, and other semantic rules are
satisfied.
● The result is a validated query tree (still not an execution plan).

4. Rewriter (views & rules)
● The rewriter subsystem expands views and applies rewrite rules.
Historically PostgreSQL has a flexible rule system which is quite general;
most uses today are views (expanded into the query).
● After rewriting, you have a transformed query tree that represents the
actual work to be planned.

5. Planner / Optimizer
● The planner/optimizer takes the rewritten query tree and builds one or
more possible execution plans.
● It is cost-based: it uses statistics (ANALYZE/vacuum-collected stats) and
configuration (cost constants) to estimate costs of plans.
● Possible plan choices include:
○ Scans: sequential scan, index scan
○ Joins: nested loop, hash join, merge join
○ Aggregates: hashed aggregate vs. sorted aggregate
○ Sort, Grouping, Limit, etc.
● The planner considers physical resources (e.g., available memory),
parallelization, and properties like "fast-start" (plans that produce first
rows quickly) vs. throughput-oriented plans.
● EXPLAIN shows the chosen plan; EXPLAIN ANALYZE runs the plan and
reports actual runtime stats (it invokes planning then executes while
collecting instrumentation).

6. Executor
● The executor runs the chosen plan. The executor is essentially a tree-
walking engine:
○ Each node type has an implementation that pulls tuples from its
children and processes them.
○ Example nodes: SeqScan, IndexScan, HashJoin, MergeJoin, Sort,
Aggregate, Limit.
● Data is produced in tuples (rows) and passed up the plan tree until the
top-level node sends rows to the client.
● The executor code is structured so each node exposes open/next/close-
like semantics (start, get next tuple, finish).

---

Performance considerations:
● Per-tuple function-call overhead and memory/cache locality matter for
performance.
● Batching and producing chunks of tuples instead of one-at-a-time can
help CPU/cache efficiency.

7. Access methods and storage
● Access methods implement how tables and indexes are read/written:
○ Heap (table) access: opens the relation’s file, reads pages (default
8KB), decodes pages and tuples.
○ Index access: B-tree (and other index types) code implements index
walks and lookup logic.
● Data is stored in pages on disk; PostgreSQL uses a shared buffer cache
in the server process to hold pages in memory.
● When scanning, PostgreSQL reads whole pages (not individual tuples),
benefits from OS page cache and PostgreSQL shared buffers.

8. MVCC, updates, and tuple versions
● PostgreSQL uses MVCC: updates create new tuple versions (new
physical tuple) rather than overwriting in place.
● Index entries reference heap tuples; because heap tuples are versioned,
index lookups often re-check visibility against heap tuple state.
● VACUUM cleans up dead tuple versions; hint bits and other optimizations
reduce overhead.

9. WAL (Write-Ahead Logging) and durability
● Modifying operations (INSERT/UPDATE/DELETE) call storage-level
functions (e.g., heap_update), which:
○ Create new heap tuples
○ Generate WAL (xlog) records describing the change
○ Insert WAL records with xlog_insert and flush according to
synchronous settings
● WAL is the primary mechanism for crash recovery and replication. The
code is pervasive whenever writes happen.
● Durability sync behavior (fsync of WAL) is important for performance vs.
safety tradeoffs; defaults are conservative.

10. File layout & low-level I/O
● Files live in the data directory (base//<relfilenode>), with additional
structures for TOAST, indexes, etc.
● Pages contain checksums, tuple headers, transaction/mvcc metadata,
and tuple data.

---

● Tools like pg_filedump (and raw inspection) can be used for forensics
and debugging.

11. Operator & function invocation
● Operators (>, =, custom op) and functions are implemented as
procedures (C functions, or extensions, or PL languages).
● During planning, operator resolution consults the system catalogs to find
the implementation function (via pg_proc, pg_operator).
● Operators and functions are invoked at runtime; extensibility is a core
feature (new types/operators/functions are supported).

12. Parallelism and newer features
● Planner supports parallel query execution, adding worker processes as
needed. This increases complexity in planning and execution.
● Extensions, custom access methods, and custom protocols/drivers can
be implemented — the system is designed for extensibility.

13. Practical takeaways
● Many performance issues are planner/optimizer-related: bad plans
typically come from outdated or missing statistics, wrong cost settings,
or queries that prevent good plans.
● EXPLAIN and EXPLAIN ANALYZE are the primary tools for understanding
query plans and run-time behavior.
● Storage and WAL behavior are critical for write performance — hardware
and fsync settings matter.
● The PostgreSQL source (parser, rewriter, planner, executor, access
methods, WAL) is well-structured; reading subsystem READMEs and
source files is useful if you want to dive in.
● Tools like tcpdump/wireshark (for protocol), pg_filedump (for on-disk
pages), and psql tab-completion internals are handy for debugging.
Recommended next steps (if you want to dig deeper)
● Read the source READMEs for parser, planner, executor, and access
methods in the PostgreSQL source tree.
● Use EXPLAIN and EXPLAIN ANALYZE on slow queries; check statistics
(ANALYZE) and relevant indexes.
● Learn to capture and decode protocol traces (tcpdump/Wireshark) for
client/server debugging.
● Read documentation and talks about WAL/replication and hardware
choices for I/O optimization.
● Explore extensions and how operators/functions are registered in system
catalogs (pg_proc, pg_operator, pg_type).

---

