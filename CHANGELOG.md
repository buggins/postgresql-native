# Changelog

All notable changes to postgresql-native are documented here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
project uses [semantic versioning](https://semver.org/).

## Unreleased

## 0.9.0 (2026-12-30)

dbwire 1.0, with two security fixes, so upgrading is recommended. A minor
release because of the change to connection strings.

### Changed

- Requires dbwire `~>1.0`. A project that uses several of the connectors, or ddbc, needs releases of all of them
  that accept dbwire 1.0.
- An `@` in the path or a parameter's name of a connection string must be percent-encoded: write
  `postgresql://host/a%40b`, not `postgresql://host/a@b`. In a parameter's value it still needs no encoding
  (buggins/dbwire#126).

### Fixed

- Errors about a connection string no longer show a password with an unescaped `/` or `?`. A string such as
  `postgresql://user:12/34@host/db` is refused; it was read as host `user`, port 12, so the client tried to connect to the
  wrong host (buggins/dbwire#126). `postgresql://user:12?x=34@host/db` is still read that way, because an `@` in a
  parameter's value is allowed: percent-encode passwords.
- A secure connection that must verify the server's name is refused when there is no name. With an empty name
  in `host` next to `hostaddr`, e.g. `host=db1, hostaddr=10.0.0.1,10.0.0.2` (note the comma), or an empty host set in
  code, any certificate of a trusted CA was accepted (buggins/dbwire#127). Such a connection now needs the name.

## 0.8.1 (2026-12-04)

The pool's idle check moves into `Connection.idleConnectionAlive()` (dbwire's
`IdleCheck`, #72), and in fiber mode it also sees connections dropped without
a `FATAL` message; dbwire 0.9.13.

### Fixed

- In fiber mode, the pool no longer hands out a connection that was dropped without a `FATAL` message while it
  was idle (a server restart, a network drop): dbwire 0.9.13's vibe.d transport reports the end of the stream to
  the idle check (buggins/dbwire#120). Thread mode saw it already (#72, PR #73).

### Changed

- The pool's check of idle connections (#58) moved into `Connection.idleConnectionAlive()`, dbwire's new
  `IdleCheck` (buggins/dbwire#102), which dbwire's pool core calls for every idle connection before handing it
  out. The result is the same: what the server sent while the connection was idle is read, and one it ended (a
  `FATAL` error, e.g. `pg_terminate_backend`, `idle_session_timeout`) is closed and replaced instead of failing the
  first query. The check now comes before the `pool_ping_after_idle` ping (#72, PR #73).
- Requires dbwire `~>0.9.13`.

## 0.8.0 (2026-11-27)

A client-side command timeout that cancels the statement and keeps the
connection, reported as `StatementTimeoutException` (#62); dbwire 0.9.10.
A minor release: new API.

### Added

- A client-side command timeout: `command_timeout` (`ConnectionOptions.commandTimeout`, seconds, may be
  fractional), changed on an open connection through `Connection.commandTimeout` from the next request. It limits
  how long a request waits for the server's data, summed over its reads. When it runs out, the statement is
  cancelled (a CancelRequest) and `StatementTimeoutException` (a `ServerException`, SQLSTATE 57014) is thrown; the
  connection stays usable. A statement that ended before the cancel reached the server keeps its result. After the
  cancel, 5 seconds without data close the connection, as does a timeout when the server gave no cancel key. Sending
  is limited by `sendTimeout`, not by this timeout. Not for COPY and pipelines.
  `resetSession` (and so `ConnectionPool`) restores the value of the options. Unlike the server's
  `statement_timeout`, it can be told apart from a cancel, and it also covers a server that stops sending. For
  ddbc's `Statement.setQueryTimeout` (#62).

### Changed

- Requires dbwire `~>0.9.10`, whose TLS transport sees data it has already received (buggins/dbwire#103), which
  the command timeout's wait needs over TLS.

## 0.7.0 (2026-11-25)

Transactions after errors: `commit()` of a failed transaction block throws
instead of losing the work silently, and the pool drops connections the server
ended while they were idle (#58). The `commit()` change can break code that
swallowed an error inside a block, hence a minor release.

### Changed

- `commit()` of a failed transaction block throws `ServerException` with SQLSTATE `25P02` (after ending the
  block), instead of returning as if it had committed: the server only rolls a failed block back, and answers its
  `COMMIT` with `ROLLBACK` and no error, so the work was lost silently (#58). Code that swallowed an error inside
  a block and then called `commit()` now gets this exception.

### Fixed

- `ConnectionPool.lockConnection` drops a connection the server ended while it was idle (`pg_terminate_backend`,
  `idle_session_timeout`) and takes another, instead of handing it out to fail on the first query; the ping
  after `pool_ping_after_idle` came too late for that (#58).

## 0.6.3 (2026-11-23)

`io` and `io_mode` given together: the modes are compared, not the text, with
dbwire's shared keyword handling; dbwire 0.9.9.

### Fixed

- `io` and `io_mode` given together: the modes are compared, not the text, so
  `io=auto&io_mode=auto_` is accepted, and an invalid value is reported as such
  (`io=fibers&io_mode=phobos`: "Invalid value 'fibers' for 'io'"), not as a
  conflict. The keywords are normalized by dbwire's `normalizeIoModeKey`
  (buggins/dbwire#95), shared by all connectors (#54). Requires dbwire 0.9.9.

## 0.6.2 (2026-11-18)

The I/O mode keyword `io_mode` is also accepted as `io` for short, as in all
connectors; dbwire 0.9.8.

### Added

- The I/O mode keyword `io_mode` can also be given as `io` for short, as in all
  connectors (buggins/dbwire#83, #50). Giving both with different values is an
  error; a connection string's `io` overrides a service's `io_mode`. Requires
  dbwire 0.9.8.

## 0.6.1 (2026-11-12)

A `PooledConnection` collected by the garbage collector no longer crashes;
dbwire 0.9.6.

### Fixed

- A `PooledConnection` finalized by the GC (a field of an object nobody
  references) no longer resets its session from the finalizer, which crashed
  with `InvalidMemoryOperationError`, or with a segfault when the pool was
  finalized first (at exit). It now touches neither the pool nor the
  connection, which stays checked out: call `release` before dropping an
  object that holds one (#46). Needs dbwire 0.9.6 (dbwire#79).

## 0.6.0 (2026-11-10)

The fixes and improvements from a code review: robustness, security and
thread safety (#34), performance and benchmarks (#35), float text (#36),
attributes, D idioms and dip1000 (#37); and dbwire 0.9 (#32, #42).

### Added

- Benchmarks (`dub run :bench -b release`, #35): queries, parameters,
  inserts, value conversions and COPY against an in-memory fake server;
  results in `doc/benchmarks.md`.

### Changed

- Performance (#35, `doc/benchmarks.md`): rows are decoded from one copy of
  each DataRow (values are slices of it; rows over 16 KiB copy each value),
  and message bodies are read in place; parameters are
  encoded straight into the Bind message, which each connection reuses;
  `?` placeholders are rewritten once for repeated SQL; `insert` builds its
  SQL once per call; COPY IN escapes runs at once and sends large data
  without copying it; COPY OUT fields are slices of the data; numeric,
  date/time, `inet` and array text are written without `format`; rows read
  by column name use an index for results of 32 or more columns. Typical
  gains: 3-4 times for reading rows and COPY OUT, 5-6 times for statements
  with parameters, 10 times or more for `insert` and array parameters.
- `exec` with parameters skips the rows without decoding them; notices
  are parsed only when `onNotice` is set.
- `parseTextLine` and `parseCsvLine` return slices of the line for fields
  without escapes or doubled quotes.
- `@safe` code can pass a `Variant` variable to `query`, `exec`,
  `queryRow`, `queryValue`, `PreparedStatement.query`/`exec`,
  `Pipeline.add`, `CopyIn.writeRow` and `encodeParam`: arguments are taken by
  `auto ref`, so the `Variant` isn't copied (#37). `Pipeline.add` refuses a
  `Variant` holding a type it can't send before copying it.
- **Breaking:** `queryRow!S` and `insert` with structs that have a `Variant`
  field are `@system` (#37): copying and assigning a `Variant` is, and they
  no longer trust those copies, which also hid the `@system` copies of other
  field types. Call them from `@system` or `@trusted` code. `query!S`
  (`RowRange`) was already `@system` for such structs.
  `postgresql.mapping.hasVariantField` was removed.
- Connection keyword values (`sslmode`, `target_session_attrs`, ...) map to
  their enum members by name, no longer by position (#37).
- `float4`/`float8` text (`getString` of binary values, geometric types,
  float arrays, float parameters sent as text, COPY IN rows) takes its digits
  from dbwire's `shortestDigits` (#36) instead of trying `%e` precisions with
  `strtod` and a `BigInt` tie check: the same text, about 7 times faster and
  80 instead of about 1.5 KB allocated per typical value.

- dbwire 0.9 (`~>0.9.2`): from its code review, robustness fixes (huge TZif
  counts, a socket that can't be created moves on to the next address),
  faster charset conversions, fewer allocations, and dip1000 builds; 0.9.2
  adds the shortest float digits.
- `connect_timeout=0` waits without a time limit, as in libpq. It used to
  mean the default of 15 seconds, because dbwire 0.8 failed at once on a
  zero timeout. `ConnectionOptions.connectTimeout = Duration.zero` means the
  same.
- `sslmode=verify-ca` needs a CA file (`sslrootcert`, or
  `~/.postgresql/root.crt`), as in libpq (#34). It used to fall back to the
  system's trusted CAs, which without the host name check accepts any
  certificate they issued. `verify-full` still uses the system's CAs when no
  CA file is given.
- The default client key `~/.postgresql/postgresql.key` must not be
  accessible to group or others (0600, or 0640 when owned by root), as libpq
  checks (#34).
- `ConnectionPool` clears `onNotice` and `onNotification` when a connection
  is returned (#34). An exception from these callbacks closes the connection
  (now documented).
- `ConnectionOptions.toString` shows `password` and `tls.keyPassword` as
  `***` (#34).
- dbwire `~>0.9.3` (#42): a `?password=` or `sslpassword=` in a connection URI is
  masked in error messages; a tiny positive timeout no longer means "no
  limit"; float text 4 to 5 times faster
  outside about 1e-20…1e35, without allocating. The float text layout
  (`formatDigits`) and the date/time text buffer (`TextBuffer`) now come from
  dbwire (the same text).

### Fixed

From the code review (#34):

- Statements with more than 32767 parameters failed with "Invalid parameter
  count" and closed the connection (the count is unsigned); `insert` of
  structs with 33 or more fields reached it.
- Pipelines: a CloseComplete (after `PreparedStatement.close`, or when the
  statement cache evicted an entry) failed the pipeline and closed the
  connection; an evicted statement of the same pipeline was closed before
  its Bind. Evicted statements are now closed after the pipeline.
- A value that fails to encode with an exception other than
  `ClientException` (e.g. a `dchar` surrogate) left the connection busy;
  a NUL character in the SQL or a parameter over 2 GB closed it. Both leave
  the connection ready now.
- `query!T`: a value that doesn't fit its field (or a missing column) left
  the connection busy; the result is closed now.
- COPY OUT rows that don't match the expected format throw
  `ClientException` (was `ProtocolException`) and the rest of the copy is
  read, so the connection is ready again. `CopyIn.abort` on a connection a
  FATAL error closed no longer hides that error.
- `getDouble` of a numeric beyond `double.max` returns an infinity instead
  of throwing `ConvException`; reading invalid UTF-8 (SQL_ASCII databases)
  as `wstring`/`dstring` throws `ClientException`.
- Server data that nests without limit (anonymous records in records,
  array text with more than 6 dimensions, cyclic type definitions) throws
  instead of overflowing the stack.
- A message length alone no longer allocates its buffer: it grows as the
  bytes arrive, messages before the login completes are limited to 1 MiB,
  and a buffer grown for a large message (above 1 MiB) is released after it.
- Failover: status reported by an earlier host (e.g. `in_hot_standby`)
  no longer counts for the next one, which could reject a primary with
  `target_session_attrs=primary`.
- A fiber-mode connection used from another thread (a new request, reading
  a result, COPY) is refused before anything changes; it used to close the
  connection from that thread. `close()` from another thread only marks it
  closed.
- `waitForNotification` with a timeout over 292 years returned at once.
- Statements parsed by a failing pipeline or type lookup are closed on the
  server; the type lookup works again after a `DEALLOCATE` of its statement.
- `builtinType` returned the shared built-in type table's objects as
  mutable; it returns `immutable(PgType)`, and `PgType.element` and
  `fieldTypes` are `const`.
- `Connection` and `ConnectionPool` copy the `hosts` and
  `runtimeParameters` of their options, which the caller may change later.
- Geometric values and float text no longer depend on the C library's
  locale (`setlocale(LC_NUMERIC, ...)` with a decimal comma broke them).

From the performance work (#35):

- `query`, `exec` and `PreparedStatement.query`/`exec` with a `const`
  argument (e.g. a `const Date`), and `Pipeline.add` with one, failed to
  compile.
- `getLong` (and `get!int`, ...) of an integral numeric with a scale, e.g.
  `5.00` from a `numeric(10,2)` column, threw "out of long's range".
- `getDouble` of a numeric is correctly rounded (it went through Phobos'
  `to!double`, which can be one unit in the last place off).

From the attribute and idiom review (#37):

- `getDouble` of a value in text format (e.g. from `querySimple`) is
  correctly rounded, as `float8` values in binary format already were.
- `get!ulong` of a numeric in binary format is computed from its digits;
  a fractional value throws "is not an integer" as `getLong` does.

## 0.5.0 (2026-11-07)

### Added

- `hostaddr` (and `PGHOSTADDR`, `ConnectionOptions.hostAddress`, #19):
  connect to numeric addresses while the host names serve TLS name checks,
  the password file and messages (`Connection.host` is the name,
  `Connection.address` the address); one address per host for failover.
- Connection services (#19): `service` and `servicefile` keywords,
  `PGSERVICE` and `PGSERVICEFILE`; `pg_service.conf` sections from the
  user's file, then the system's (`PGSYSCONFDIR`). The service's keywords
  come after the connection string's and before the environment's, as in
  libpq.
- Unix-domain sockets (#19): a host that starts with `/` is the server's
  socket directory (`host=/var/run/postgresql` connects to
  `/var/run/postgresql/.s.PGSQL.5432`; in URIs percent-encoded,
  `postgresql://%2Fvar%2Frun%2Fpostgresql/db`), one that starts with `@` a
  Linux abstract socket (thread mode only). In thread and fiber mode, with
  failover between sockets and TCP hosts; cancel requests use the socket
  too. As in libpq, TLS is never used over a socket, whatever `sslmode`
  says. The default host stays `localhost` over TCP. A socket directory also
  matches `localhost` lines of the password file.
- `requirepeer` (and `PGREQUIREPEER`, `ConnectionOptions.requirePeer`, #19):
  the operating-system user the server must run as, checked on Unix-domain
  sockets.
- Certificate revocation lists (#19): `sslcrl` and `sslcrldir` (and
  `PGSSLCRL`, `PGSSLCRLDIR`, `ConnectionOptions.tls.crlFile`/`crlDir`);
  `~/.postgresql/root.crl` by default when it exists. The server's whole
  certificate chain is checked, as in libpq.

### Changed

- dbwire 0.8 (`~>0.8.0`: CRLs, Unix-domain sockets).

## 0.4.0 (2026-11-06)

### Added

- SCRAM-SHA-256-PLUS channel binding (`tls-server-end-point`, #13): over
  TLS, logins bind the SCRAM exchange to the server's certificate, so a man
  in the middle with another certificate can't relay them.
  `channel_binding=prefer` (the default) uses it when the server offers it,
  `require` refuses logins without it, `disable` never uses it.
  `Connection.authMethod` reports `scramSha256Plus`.

### Changed

- dbwire 0.7 (`~>0.7.0`).
- `waitForNotification` waits on the socket (dbwire's `waitForData`)
  instead of checking every few milliseconds: a notification is returned as
  soon as it arrives.
- `timestamptz` text and `SysTime` local times follow the tz database's rules
  everywhere: the local mean time before a zone's first transition (e.g.
  Asia/Kathmandu before 1920) and daylight saving time after 2037 (from
  dbwire 0.7, buggins/dbwire#33). The integration tests compare them with the
  server's text from 1850 to 2200. Client and server each use their own tz
  database: when their tzdata releases differ, historical values revised in
  between (rare after 1970) differ too.

## 0.3.0 (2026-11-06)

### Added

- Parameter values known only at run time, for drivers such as ddbc's
  (#24): `Connection.query(sql, Variant[])`, `exec(sql, Variant[])`,
  `PreparedStatement.query(Variant[])` and `exec(Variant[])`; an empty
  `Variant` or `null` is NULL; `byte[]` values are sent as `bytea`.

### Changed

- Values of text types (`text`, `varchar`, `char(n)`, `name`, enums,
  `citext`) are read by the other getters as text-format values are:
  `getLong` of `'17'`, `getBool` of `'t'`, `getDate` of `'2026-11-06'`
  (before, only text-format values were parsed).

### Fixed

- `get!ulong` and the other unsigned integer conversions accepted negative
  values (a signed/unsigned comparison).

## 0.2.0 (2026-11-06)

### Added

- COPY and LISTEN/NOTIFY (#8): `copyIn` (`CopyIn`: raw `write`, `writeRow`
  and `writeStruct` in text, CSV and binary formats, 64 KiB messages, server
  errors noticed while writing, `finish`, `abort`), `copyInto` (column types
  looked up for binary rows), `copyInsert` (structs by binary COPY);
  `copyOut` (`CopyOut`: chunks, `readAll`/`readText`, rows parsed from text,
  CSV and binary data, `columnTypes` for typed getters); `listen`,
  `unlisten`, `unlistenAll`, `notify`, `pollNotifications`,
  `waitForNotification` (timeout, thread and fiber mode), `onNotification`.
- More types (#7): arrays of any element type and dimensions (lower bounds,
  NULL elements), ranges and multiranges, composite types and records,
  enums, domains, `inet`/`cidr`, `macaddr`/`macaddr8`, `bit`/`varbit`, the
  geometric types, `pg_lsn`, `hstore`, `citext`, PostGIS
  `geometry`/`geography`, decoded from binary with `getString` equal to the
  server's text; `money`, `xml`, `tsvector`, `tsquery` and the rest stay
  text. Types of the database are looked up in `pg_type` once per connection
  (`ColumnInfo.type`, `PgType`, `clearTypeCache`). `Value.get!T` (and
  `Row.get!T`) converts to any supported D type: D arrays (nested for more
  dimensions), `Range!T`, structs from composite values, `Inet`,
  `BitString`, `Point`..., `string[string]`; new getters `getArray`,
  `getRange`, `getMultirange`, `getRecord`, `getInet`, `getBitString`,
  `getHstore`. The same types work as parameters and in struct mapping.

### Changed

- Values of `inet`, `cidr`, `macaddr`, `macaddr8`, `bit`, `varbit`, the
  geometric types, `pg_lsn`, arrays, ranges, multiranges, composite types
  and enum arrays now come in binary format (`ColumnInfo.format`); their
  `getString` is unchanged (the server's text). `getVariant` holds `Inet`,
  `BitString` and the geometric structs for those types instead of their
  text, and `getBytes` of a `macaddr`/`macaddr8` gives its 6 or 8 bytes.
- The struct mapping attributes (`@column`, `@ignore`) moved to
  `postgresql.attributes`; `postgresql.mapping` and `postgresql` still
  export them.

### Fixed

- A notice or notification arriving alone, while the connection was idle or
  during `COPY FROM STDIN`, made the reader wait for another message.

## 0.1.0 (2026-11-06)

### Added

- Repository scaffold (#1): dub package `postgresql-native` (module
  `postgresql`) on dbwire 0.6, CI on Linux, Windows and macOS with DMD and LDC
  down to frontend 2.097, integration test runners (threads, vibe.d fibers,
  vibe-core 1.x) against PostgreSQL 13, 14, 16 and 18, lint and documentation
  checks.
- Connecting (#2): the startup message (protocol 3.0, or 3.2 with
  `max_protocol_version=3.2`, negotiated down by older servers); TLS through
  SSLRequest or direct TLS (PostgreSQL 17+, ALPN `postgresql`) with libpq's
  `sslmode` values, certificate verification and client certificates;
  SCRAM-SHA-256 (with SASLprep), MD5 and cleartext passwords, `require_auth`
  and `channel_binding` options; connection strings as URIs and `key=value`
  with libpq's keywords; failover over several hosts; simple queries with
  streamed text rows, command tags and affected-row counts; errors and notices
  with all their fields; transaction status, run-time parameters reported by
  the server.
- Results and basic types (#3): `query` runs one statement with the extended
  protocol (parse and describe, then bind and execute) and requests the binary
  format for the types it decodes: `bool`, `int2`/`int4`/`int8`, `oid`,
  `float4`/`float8`, `numeric` (exact, as dbwire `Decimal` when it fits; NaN
  and infinities), text types, `bytea`, `"char"`, `uuid`, `json`/`jsonb`,
  `date`, `time`, `timetz`, `timestamp`, `timestamptz` (microseconds,
  infinities, BC years) and `interval`; other types come as text.
  `querySimple` keeps the simple protocol (several statements, text values).
  Typed getters on rows and values (`getString` gives the server's own text
  for every decoded type, `getLong`, `getDouble`, `getDecimal`, `getBytes`,
  `getDate`, `getDateTime`, `getSysTime`, `getTimeOfDay`, `getDuration`,
  `getInterval`, `getUUID`, `getVariant`, ...), which also parse text values.
- Parameters and statements (#4): `query`/`exec` with parameter values
  (`$1`... or `?`, rewritten outside quotes, dollar quotes and comments; `??`
  is a literal `?`; option `rewritePlaceholders`). Values are encoded for the
  parameter types the server infers: binary when the D type matches (integers
  range-checked, floats, `bool`, `bytea`, dates, times, timestamps,
  intervals, `uuid`), otherwise text the server parses (`Decimal`, strings
  for any type); `null`/`Nullable`/`Variant` supported. A per-connection
  statement cache (`statementCacheSize`, default 100; 0 for the unnamed
  statement) makes repeated SQL one round trip; evicted statements are closed
  with the next request, and statements invalidated by schema changes or
  `DISCARD ALL` are parsed again. `prepare` returns a `PreparedStatement`.
  `QueryResult.nextResult` moves through the result sets of a multi-statement
  `querySimple`.
- Statements in depth (#5): transactions (`begin` with isolation level,
  read-only and deferrable; `commit`, `rollback`, savepoints,
  `setSessionDefaults`, `inTransaction`, `transactionFailed`); `cancel()` from
  another thread or task through a CancelRequest on a second connection
  (encrypted like the session, protocol 3.2 keys included);
  `statementTimeout` (the server's `statement_timeout`); pipelines
  (`Connection.pipeline`): statements sent together, parsed in one round trip
  when new, answered in order, as one implicit transaction or independently.
- High-level API, pool, connection strings (#6): struct mapping
  (`query!T`, `queryRow!T`, `queryValue!T`, `insert` with multi-row `INSERT`s
  of up to 1000 rows, atomic; `@column`, `@ignore`; enums by name or value,
  `Nullable`, `Variant`); `ConnectionPool` for threads and vibe.d fibers on
  dbwire's `PoolCore` (`pool_*` keywords), with `Connection.resetSession` on
  release (as `DISCARD ALL`, keeping the statement cache);
  `fromEnvironment` (the `PG*` variables, `PGTZ`); the password file
  (`passfile`, `~/.pgpass`); the default TLS files in `~/.postgresql`;
  `target_session_attrs`, `load_balance_hosts`, `ssl_min_protocol_version`,
  `ssl_max_protocol_version`; URIs with a user but no host
  (`postgresql://user@/db`). Integer enums are sent by name to non-numeric
  parameters. Examples for threads and vibe.d.
