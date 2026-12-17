# Kinetica JDBC/KiSQL

## Version 7.2

### Version 7.2.3.36 - 2026-12-17

#### Changed
-   Updated underlying Java API to 7.2.3.35.


### Version 7.2.3.35 - 2026-12-04

#### Changed
-   Updated underlying Java API to 7.2.3.34.

#### Fixed
-   `DatabaseMetaData.getTables()`, `getColumns()` and `getTablePrivileges()`
    returned nothing when given the catalog name that `getCatalogs()` reports,
    so a tool that walks catalog, then schema, then tables saw an empty
    database.  Each now accepts the catalog name in any case, and all report
    the same name, `KINETICA`, in their catalog column.
-   `DatabaseMetaData.getCatalogs()` named its one column `TABLE_CATALOG`, so
    reading it as `TABLE_CAT`, the name JDBC specifies, failed with "Column
    not found".  Code that read it by the old name must now use `TABLE_CAT`.
-   `DatabaseMetaData.getSchemas()` with no arguments failed with "Cannot apply
    'AND' to arguments of type '<CHAR(8)> AND <VARCHAR(256)>'".


### Version 7.2.3.34 - 2026-12-01

#### Changed
-   Switched client version header key from `User-Agent` to `X-Kinetica-Client`.
-   Updated underlying Java API to 7.2.3.33.

#### Fixed
-   Race condition that could cause the version to be reported as unknown.

#### Security
-   Upgraded SLF4J from 2.0.13 to 2.0.17.
-   Upgraded Logback from 1.3.16 to 1.5.38, as 1.3.x is EOL; API unaffected, but
    for clients that run Logback's socket server, place Janino on the classpath,
    or let their Logback configuration file be written by others, fixes:
    -   CVE-2026-1225
    -   CVE-2026-9828
    -   CVE-2026-10532
    -   CVE-2026-13006


### Version 7.2.3.33 - 2026-11-18

#### Changed
-   Updated underlying Java API to 7.2.3.32.

#### Fixed
-   Only the cluster whose head rank is unreachable at its advertised addresses
    operates in degraded mode; HA discovery still continues on.
-   Honored disabling of auto-discovery even after fail-over/fail-back.
-   On Windows, `UPLOAD FILE` failed for every file as matching no local file,
    or uploaded nothing.
-   `UPLOAD FILE` read a file name holding `[` or `{` as a pattern, so
    `'q[1].csv'` uploaded `q1.csv` instead, or failed as matching nothing.


### Version 7.2.3.32 - 2026-11-16

#### Changed
-   Updated underlying Java API to 7.2.3.31.

#### Security
-   Upgraded Snappy from 1.1.10.8 to 1.1.10.9; JDBC unaffected, but for clients
    that use decompression through the embedded Snappy library, fixes:
    -   CVE-2026-93451
    -   CVE-2026-108106
    -   CVE-2026-116590


### Version 7.2.3.31 - 2026-11-15

#### Changed
-   `UPLOAD FILE` now fails when a file pattern matches no local file or when
    two of its files would be uploaded to the same KiFS path.
-   Updated underlying Java API to 7.2.3.30.

#### Fixed
-   `DatabaseMetaData.getTables()` returned no tables when its types included
    `TABLE`, so a tool asking for tables and views listed only views; and
    `getTableTypes()` reported `BASE TABLE` where `getTables()` reports
    `TABLE`.
-   `UPLOAD FILE` given a file by name also uploaded files of the same name
    from the subdirectories beside it, and `UPLOAD FILE ... INTO '~'` failed
    with "Remote directory does not exist".
-   A key lookup (`KI_HINT_KEY_LOOKUP` or `UseKeyLookup`) returning more than
    one page could return the first page again in place of a later one after
    a fail-over or shard-map change.
-   A connection to an HTTPS server that reset the connection during the TLS
    handshake failed with a certificate error advising a trust store, instead
    of being retried or failed over.
-   An INSERT that lost its connection to the server was reported as
    "Table ... does not exist!".

#### Removed
-   Support for Kinetica 7.1 and earlier databases.


### Version 7.2.3.30 - 2026-11-09

#### Changed
-   Updated underlying Java API to 7.2.3.29.

#### Fixed
-   Writes failed, or failed over and back repeatedly, for several seconds
    after a cluster was taken offline and back online, with `[HA] Unavailable:
    Producer not available` or `Consumer not created`.  Such a request is now
    re-sent to the same server after a wait (1 second, doubling to 8); a bulk
    INSERT can wait up to about 39 seconds before failing over.
-   A connection authenticated with an OAuth token did not fail back to its
    primary cluster.


### Version 7.2.3.29 - 2026-10-29

#### Added
-   Each connection is its own session for SQL `#name` temp tables: two
    connections for the same user no longer share one `#name`.  Closing a
    connection drops the temp tables it created.
-   `SessionId` connection property, and KiSQL `--sessionId` option, to use a
    given session for `#name` temp tables, so several connections can share
    them.  The caller drops that session with `/drop/session`; closing the
    connection does not.
-   `SET CATALOG <name>`, and `Connection.setCatalog()`, make a federated data
    source's catalog the default for unqualified table names; `KINETICA` or an
    empty name returns to the local catalog.  INSERTs into a catalog-qualified
    table are executed by the server.

#### Changed
-   The shaded JAR no longer carries Snappy's compiled library for less
    frequently used platforms.  On any other platform the client warns and sends
    requests uncompressed.
-   Removed unused classes in the bundled/relocated Apache HttpClient & Commons
    Lang libraries.
-   Used `minimizeJar` to reduce the size of published JARs.
-   Ingested timestamp values are now assumed to be in UTC.
-   INSERT into a view or materialized view fails with `... of type: VIEW` or
    `... of type: MATERIALIZED VIEW`, naming which of the two it was.
-   Upgraded Jackson libraries to 2.22.4.
-   Updated underlying Java API to 7.2.3.28.

#### Fixed
-   `DatabaseMetaData.getDriverVersion()`, and so KiSQL's `\v`, reported
    `7.2.3` for every 7.2.3.x release, and `Driver.getMajorVersion()` and
    `getMinorVersion()` reported 2.0.  Both now report the driver's actual
    version.
-   INSERT rejected a string value the driver could not convert to its
    column's type, even one the server accepts through SQL.  On a 7.2.3.18 or
    later server, the driver now sends such a column as a string for the server
    to convert.


### Version 7.2.3.28 - 2026-09-30

#### Changed
-   Updated underlying Java API to 7.2.3.27.

#### Fixed
-   Regression with `INSERT INTO...SELECT...FROM FILE` with out-of-order column
    selection.


### Version 7.2.3.27 - 2026-09-29

#### Added
-   `DriverManager.setLoginTimeout()` is now honored: a connection attempt that
    outlives it fails with `SQLTimeoutException` rather than running to
    completion, which bounds a connection to an unreachable server.  Callers
    that already set one -- including pools that set it from their own
    connection timeout -- will now see slow attempts fail at the timeout
    instead of succeeding late.  Zero, the default, still waits indefinitely.

#### Changed
-   Updated underlying Java API to 7.2.3.26.

#### Fixed
-   `clearBatch()` no longer throws `NullPointerException`.
-   `Statement.executeBatch()` no longer re-runs the previous batch.
-   Misreporting of some complex column type classes & names.


### Version 7.2.3.26 - 2026-09-20

#### Added
-   OAuth authentication, selected with `AuthMethod=oauth` and configured
    through the `Auth.` namespace: `Auth.issuer`, `Auth.clientId`,
    `Auth.clientSecret`, `Auth.scope` and so on.  Existing `UID`/`PWD` and
    `OAuthToken` connections are unaffected, and `docs/CONNECTION_GUIDE.md`
    covers the surface in full.
    - `OAuthGrant` chooses the flow: `client_credentials` for a service
      account, `jwt-bearer` for a key-pair service identity signed with an
      unencrypted PKCS#8 key, `authorization_code` for browser sign-in with
      PKCE, plus `device_code`, `refresh_token` and `token-exchange`.
    - `AuthProvider` adopts a provider's vocabulary: `entra`, `okta`, or
      `command` to take a token from an external program.
    - `AuthPluginClass` names your own credential provider class.
    - `OAuthTokenCache` says where acquired tokens are kept, one of `none`,
      `memory` (the default) or `system`.

#### Changed
-   Updated underlying Java API to 7.2.3.25.


### Version 7.2.3.25 - 2026-09-11

#### Changed
-   `DisableMultiheadInsert` and the `KI_HINT_DISABLE_MULTIHEAD` hint now only
    control where an INSERT's rows are sent, not how the statement is run.  Use
    `KI_HINT_SERVER_SIDE_INSERT` to have a statement forwarded as SQL text.
-   Upgraded jline libraries to 3.30.16 and removed unneeded jline packages;
    closes CVEs:
    - CVE-2026-56740
    - CVE-2026-56741
-   KiSQL now gets a full interactive terminal when run from a shaded driver.

#### Fixed
-   Disabling multi-head ingest now routes through the head node properly.
-   An upsert quietly behaved as a plain insert when multi-head ingest was off.
    Under `DisableMultiheadInsert` or `KI_HINT_DISABLE_MULTIHEAD`, a simple
    `INSERT ... VALUES` ignored the statement's own insert hints and
    `OPTIONS(...)`, including `KI_HINT_UPDATE_ON_EXISTING_PK`, so rows with an
    existing primary key were not updated.
-   An INSERT against a table that has mutated will be retried after updating
    the cached copy of that table's DDL.
-   Binding a number to a `timestamp` parameter, as
    `setObject(n, epochMillis, Types.TIMESTAMP)` does, converts properly.
-   `ResultSetMetaData.isSigned()` now responds `false` for `ulong` and
    non-numeric columns.
-   The `fullshaded` driver emits log output again.


### Version 7.2.3.24 - 2026-08-20

#### Changed
-   Updated underlying Java API to 7.2.3.24.

#### Fixed
-   Corrected `ResultSet` implementations to throw `SQLException` instead of
    `RuntimeException`, when encountered, for row-paged & key-lookup results.


### Version 7.2.3.23 - 2026-08-13

#### Changed
-   A key lookup whose value cannot be parsed as the shard key's type, such as
    a malformed UUID, now reports an error instead of returning an empty
    result set.
-   Replaced the ThreeTen Backport (`org.threeten:threetenbp`) date/time
    library with the built-in `java.time` package, removing the dependency.
-   Upgraded json library to 20260814.
-   The bundled json library is now relocated to `com.gpudb.json` in the
    shaded drivers, so it no longer collides with an `org.json` version
    shipped by the host application.
-   Updated underlying Java API to 7.2.3.23.

#### Fixed
-   Shard key calculation for `timestamp` columns holding a value outside the
    supported year range of 1000-2900, which was encoded as though it were in
    range; a BC timestamp no longer yields the same shard key as the AD
    timestamp of the same year.  Affects the routing of INSERTs and the
    results of key lookups on such a column.
-   Mixing non-query and query statements on the same `Statement` object.
    Results from an earlier execution were left in place, so `getResultSet()`
    and `getUpdateCount()` could report on the wrong statement, and reusing a
    `Statement` after a DDL or DML statement could yield no rows or throw a
    `NullPointerException`.  Each execution now discards the previous results,
    and `execute()` describes the first result as `java.sql.Statement`
    specifies.
-   Parameter binding for a batched `PreparedStatement` when the same
    parameter is bound with different SQL types across rows of the batch, such
    as a typed value in one row and an untyped NULL in another.  The batch
    schema was taken from the first row while every row was encoded against
    its own type, so the server decoded later rows with the wrong schema; the
    parameter types are now reconciled across the whole batch before encoding.


### Version 7.2.3.22 - 2026-07-31

#### Changed
-   Upgraded Jackson libraries to 2.22.1.
-   Connection property names are now case-insensitive.
-   Updated logger to handle concurrent threads.
-   Updated underlying Java API to 7.2.3.22.

#### Fixed
-   Issue with reporting uploaded file names with large multi-part file uploads.
-   Issue with handling failures in large multi-part file uploads.


### Version 7.2.3.21 - 2026-07-29

#### Added
-   Gradle build support.
-   New connection options:
    - `ErrorMode`:  default error handling for INSERTs
    - `FileHasHeader`:  whether a CSV's first line is a header
    - `TokenNameClaim`:  the name of the JWT claim containing the username; used
      when connecting via OAuth

#### Changed
-   Allow insert (with truncation) of timestamps with micro/nanoseconds.
-   Updated underlying Java API to 7.2.3.21.

#### Fixed
-   Issue with user query options being ignored.


### Version 7.2.3.20 - 2026-07-08

#### Added
-   Checking of draining HA queue status on connection; fail over if so.
-   Support for UPDATE_WITH_NOW & UPDATE_WITH_USER.
-   Support for anonymous procedural DO blocks.

#### Changed
-   Upgraded jackson-databind library to 2.18.8.
-   Updated underlying Java API to 7.2.3.20.

#### Fixed
-   Used server-side INSERT when statement contains ON CONFLICT.


### Version 7.2.3.19 - 2026-05-18

#### Added
-   Passing of driver name & version in HTTP headers.
-   New driver versions with auto-loading of the driver disabled and with the
    logging configuration removed.

#### Changed
-   Updated underlying Java API to 7.2.3.19.


### Version 7.2.3.18 - 2026-05-13

#### Added
-   Preliminary support for advanced SQL Procedure syntax.

#### Changed
-   Optimized bulk ingest for single worker rank installations.
-   Updated underlying Java API to 7.2.3.18.

#### Fixed
-   Reporting of affected row counts from MERGE INTO statements.
-   Extra logging in `BulkInserter` for table permission check fails.
-   Broken logo link in readme file.


### Version 7.2.3.17 - 2026-04-26

#### Added
-   Option to change the number of automatic retries of failed requests.

#### Changed
-   KiSQL shows current (impersonated) user instead of authenticated user.
-   Updated underlying Java API to 7.2.3.17.


### Version 7.2.3.16 - 2026.04.09

#### Changed
-   Upgraded Snappy library to 1.1.10.8.
-   Updated underlying Java API to 7.2.3.16.


### Version 7.2.3.15 - 2026.03.22

#### Changed
-   Skip extra call to the database for prepare-mode inserts.
-   Upgraded Logback library to 1.3.16.
-   Updated underlying Java API to 7.2.3.15.


### Version 7.2.3.14 - 2026.03.02

#### Changed
-   Upgraded Jackson libraries to 2.18.6.
-   Updated underlying Java API to 7.2.3.14.


### Version 7.2.3.13 - 2026.03.01

#### Added
-   Support for array of bytes data type.

#### Changed
-   Upgraded Avro library to 1.12.1.
-   Updated underlying Java API to 7.2.3.13.


### Version 7.2.3.12 - 2026-02-20

#### Changed
-   Reduced timeout for checking connectivity to server-known URLs that don't
    match user-given ones.
-   Streamlined initial connection sequence when multi-head is disabled on the
    server, as is the case with Developer Edition.
-   Properly applied hostname regular expression to worker ranks during
    fail-over.
-   Default HA fail-over mode is now sequential.
-   Updated underlying Java API to 7.2.3.12.


### Version 7.2.3.11 - 2026-02-05

#### Changed
-   Better maintained ordering of cluster failover sequence when primary URL is
    specified in connection parameters.
-   Updated underlying Java API to 7.2.3.11.


### Version 7.2.3.10 - 2026-01-09

#### Changed
-   Updated underlying Java API to 7.2.3.10.


### Version 7.2.3.9 - 2025-12-18

#### Changed
-   Updated underlying Java API to 7.2.3.9.


### Version 7.2.3.8 - 2025-12-17

#### Changed
-   Upgraded compilation to Java 11.
-   Reworked concurrency-handling scheme for inserts.
-   Updated underlying Java API to 7.2.3.7.

#### Fixed
-   Issue with Snappy compression failing with large ingest payloads.
-   Issue with inserting `DATETIME` data into `TIMESTAMP` columns.


### Version 7.2.3.7 - 2025-12-08

#### Changed
-   Prevented fail-over from re-checking current cluster before failing over.
-   Fail-over/fail-back processing to handle query planner down state.
-   Connectivity to all head nodes is verified, regardless of hostname matching.
-   Updated underlying Java API to 7.2.3.6.


### Version 7.2.3.6 - 2025-12-03

#### Fixed
-   Performance degradation when hints are present in `INSERT` statements.


### Version 7.2.3.5 - 2025-12-02

#### Changed
-   Improved network overhead of inserts.
-   Avoided unnecessary conversion of binded parameterized data to string.
-   Updated underlying Java API to 7.2.3.5.

#### Fixed
-   Column types being returned with non-SQL type names in metadata.
-   Metadata not being returned in the proper order per JDBC spec.
-   Used-specified fetch size not being honored in result sets.
-   `Float` & `Double` data not being trimmed before inserting.


### Version 7.2.3.4 - 2025-11-21

#### Changed
-   Improved multi-threaded performance of multi-head ingest.
-   Updated underlying Java API to 7.2.3.4.


### Version 7.2.3.3 - 2025-11-19

#### Added
-   Complete support for 12-byte `DECIMAL` data type.
-   Support for multiple sets of parameterized query parameters.

#### Changed
-   Updated underlying Java API to 7.2.3.3.

#### Fixed
-   Preservation of HA failover order in user-given URLs.
-   Check of HA queue draining status on fail-back.


### Version 7.2.3.2 - 2025-10-07

#### Changed
-   Switched retry handler to retry on higher-level `SocketException` instead of
    lower-level `ConnectException` & `NoRouteToHostException`.
-   Updated underlying Java API to 7.2.3.1.


### Version 7.2.3.1 - 2025-09-26

#### Added
-   Support for new 12-byte `DECIMAL` type.


#### Fixed
-   Issue handling the response of a query using `KI_HINT_KEY_LOOKUP`.


### Version 7.2.3.0 - 2025-09-03

#### Changed
-   Improved efficiency of dropping temporary tables.
-   Improved data type reporting.
-   Updated underlying Java API to 7.2.3.0.

#### Fixed
-   Issue creating an external table from a remote query containing a `WKT`
    type.
-   Update count reported by `getLargeUpdateCount()`.


### Version 7.2.2.17 - 2025-11-12

#### Fixed
-   Preservation of HA failover order in user-given URLs.

#### Changed
-   Updated underlying Java API to 7.2.2.16.


### Version 7.2.2.16 - 2025-10-07

#### Changed
-   Switched retry handler to retry on higher-level `SocketException` instead of
    lower-level `ConnectException` & `NoRouteToHostException`.
-   Updated underlying Java API to 7.2.2.15.


### Version 7.2.2.15 - 2025-09-03

#### Fixed
-   Handling of multi-part KiFS upload that is too big for the target directory.

#### Changed
-   Updated underlying Java API to 7.2.2.14.


### Version 7.2.2.14 - 2025-08-24

#### Changed
-   Improved forward-compatibility for new `DECIMAL` type.
-   Upgraded Apache Commons Lang3 library to 3.18.0.
-   Updated underlying Java API to 7.2.2.13.


### Version 7.2.2.13 - 2025-08-18

#### Fixed
-   Issue with query iterating over a batch size that is greater
    than the configured `max_get_records_size` on the server.


### Version 7.2.2.12 - 2025-06-08

#### Added
-   Added HA connection string options:
    - `FailbackPollInterval`:  Seconds to wait between fail-back service polls
      of the primary cluster.
    - `FailoverOrder`:  Determines whether the cluster failed over to is
      selected randomly or in the sequence specified by the user.  Valid values
      are `RANDOM` and `SEQUENTIAL`.


### Version 7.2.2.11 - 2025-05-20

#### Added
-   Added support for the HA Replication hints when doing an INSERT:
    - `KI_HINT_REPL_NONE`
    - `KI_HINT_REPL_SYNC`
    - `KI_HINT_REPL_ASYNC`
    - `KI_HINT_REPL_SYNC_PARALLEL`
    - `KI_HINT_REPL_ASYNC_PARALLEL`
-   Added `Replication` connection string option.  Supported values are:
    - `NONE`
    - `SYNC`
    - `ASYNC`
    - `SYNC_PARALLEL`
    - `ASYNC_PARALLEL`

#### Changed
-   `NoSync` connection string option is now deprecated, but still supported.
    Use new `Replication=NONE` option instead.
-   Simplified design of fail-back poller.

#### Fixed
-   Handling of connection & fail-back when server blocks connections while
    processing HA-queued requests.
-   Fail-back poller not initiating after first fail-over/fail-back.


### Version 7.2.2.10 - 2025-04-17

#### Added
-   Handled connection scenario where primary cluster is initially down.

#### Changed
-   Updated underlying Java API to 7.2.2.9.


### Version 7.2.2.9 - 2025-03-27

#### Added
-   Retrying connections in case of HTTP 502 responses.

#### Changed
-   Updated underlying Java API to 7.2.2.8.


### Version 7.2.2.8 - 2025-02-24

#### Added
-   More error types supported in retrying connections.

#### Changed
-   Updated underlying Java API to 7.2.2.7.
-   Upgraded Logback library to 1.3.15.


### Version 7.2.2.7 - 2025-02-04

#### Changed
-   Updated underlying Java API to 7.2.2.6.
-   Switched read timeout on system status checks to the configured server
    connection timeout.


### Version 7.2.2.6 - 2025-01-31

#### Added
-   Support for JDBC `getLargeUpdateCount()`.
-   Parameters for modifying the initial connection per-server timeout and
    overall connection negotiation timeout in seconds.

#### Changed
-   Updated underlying Java API to 7.2.2.5.

#### Fixed
-   KiSQL now correctly reports counts of changed rows when greater than 2
    billion.


### Version 7.2.2.5 - 2024-12-17

#### Added
-   Support for key lookups returning a subset of a table's columns with fewer
    lookup restrictions when using `KI_HINT_KEY_LOOKUP` hint or `UseKeyLookup`
    JDBC option.

#### Changed
-   Updated underlying Java API to 7.2.2.4.
-   Inserting values with functions like `NOW()` is now handled by the JDBC
    driver via multi-head insert.


### Version 7.2.2.4 - 2024-12-03

#### Fixed
-   Queries with query parameters only returning first page of results.
-   Schema support for KiSQL command-invoked catalog queries.

#### Removed
-   Support for time zone override.


### Version 7.2.2.3 - 2024-10-29

#### Added
-   Failback to a primary cluster after failing over to a secondary cluster.

#### Changed
-   Updated underlying Java API to 7.2.2.3.
-   Upgraded Avro library to 1.11.4.

#### Fixed
-   Error message for bad URLs with auto-discovery disabled.
-   Potential resource leaks upon connection errors.


### Version 7.2.2.2 - 2024-10-24

#### Changed
-   Updated underlying Java API to 7.2.2.2.

#### Fixed
-   Issue with lookup up server version when auto-discovery is disabled.


### Version 7.2.2.1 - 2024-10-22

#### Changed
-   Reduced endpoint call overhead for connections and `RecordRetriever`.
-   Updated underlying Java API to 7.2.2.1.


### Version 7.2.2.0 - 2024-10-15

#### Added
-   OAuth2 authentication support.

#### Changed
-   Updated underlying Java API to 7.2.2.0.
-   Modified POM for publishing to Maven Central Repository.
-   Upgraded Jackson core library to 2.17.1.
-   Downgraded Logback library to 1.3.14.
-   Upgraded SLF4j library to 2.0.13.

#### Fixed
-   Issue with `fullshaded` driver terminating with no linked Snappy library.
-   Issue with default string column values overwriting blank user input.
-   Issue with `CREATE PROCEDURE` permission commands not being parsed properly.


### Version 7.2.1.0 - 2024-09-08

#### Changed
-   Updated underlying Java API to 7.2.1.0.

#### Fixed
-   Snappy error for `fullshaded` JAR.


### Version 7.2.0.7 - 2024-06-07

#### Changed
-   Better parsing of multi-line SQL terminating semicolon.
-   Updated underlying Java API to 7.2.0.5.

#### Fixed
-   Returned Time and Timestamp objects will now always output 3 milliseconds in
    their `toString()` methods.
-   Out-of-memory error when downloading large files.


### Version 7.2.0.6 - 2024-05-16

#### Added
-   Added `--stopOnFirstError` option for KiSQL.

#### Fixed
-   Thread-safety with JDBC Date fields.
-   `getTime(column).toString()` was not showing milliseconds.


### Version 7.2.0.5 - 2024-04-16

#### Added
-   Support for DataSource interface.

#### Fixed
-   `TimeZoneOverride` setting.
-   Output now works with TimeZone's default.


### Version 7.2.0.4 - 2024-04-04

#### Changed
-   Lowered default server connection timeout to 5 seconds.
-   Made server connection timeout (user-specified or default) govern connection
    timeouts in all cases of initially connecting to a server.
-   Updated underlying Java API to 7.2.0.4.


### Version 7.2.0.3 - 2024-03-20

#### Added
-   Support for unsigned long type in arrays.

#### Changed
-   Updated underlying Java API to 7.2.0.3.

#### Fixed
-   Various timezone-related issues.


### Version 7.2.0.2 - 2024-03-13

#### Changed
-   Added support for `setArray()` for query parameters.
-   Increased connection timeout from ~1 to 20 seconds to account for
    connections over high-traffic and public networks.
-   Upgraded Snappy library from 1.1.10.4 to 1.1.10.5.

#### Fixed
-   Outputting floats in scientific notation with negative-two-digit exponents.


### Version 7.2.0.1 - 2024-02-27

#### Changed
-   Upgraded Apache HTTPClient5 library from 5.3 to 5.3.1.


### Version 7.2.0.0 - 2024-02-11

#### Changed
-   Updated underlying Java API to 7.2.0.0.


## Version 7.1

### Version 7.1.10.6 - 2025-04-29

#### Added
-   Failover support for a cluster starting up and draining its HA queue


### Version 7.1.10.5 - 2024-09-08

#### Fixed
-   Snappy error for `fullshaded` JAR


### Version 7.1.10.4 - 2024-08-07

#### Changed
-   Publishing to Maven Central Repository


### Version 7.1.10.3 - 2024-08-02

#### Fixed
-   Dependency-reduced POM for `fullshaded` JAR overwriting POM for unshaded JAR


### Version 7.1.10.2 - 2024-07-15

#### Changed
-   Several security-related dependency updates
-   Updated underlying Java API to 7.1.10.2


### Version 7.1.10.1 - 2024-06-07

#### Changed
-   Updated underlying Java API to 7.1.10.1

#### Fixed
-   Returned Time and Timestamp objects will now always output 3 milliseconds in their toString() methods
-   Out-of-memory error when downloading large files


### Version 7.1.10.0 - 2024-05-16

#### Added
-   Added --stopOnFirstError option for KiSQL

#### Fixed
-   Thread-safety with JDBC Date fields
-   getTime(column).toString() was not showing milliseconds


### Version 7.1.9.22 - 2024-04-16

#### Fixed
-   TimeZoneOverride setting
-   Output now works with TimeZone's default


### Version 7.1.9.21 - 2024-04-04

#### Changed
-   Lowered default server connection timeout to 5 seconds
-   Made server connection timeout (user-specified or default) govern connection
    timeouts in all cases of initially connecting to a server
-   Updated underlying Java API to 7.1.9.18


### Version 7.1.9.20 - 2024-03-20

#### Changed
-   Updated underlying Java API to 7.1.9.17


### Version 7.1.9.19 - 2024-03-13

#### Changed
-   Increased connection timeout from ~1 to 20 seconds to account for
    connections over high-traffic and public networks
-   Upgraded Snappy library from 1.1.10.4 to 1.1.10.5
-   Updated underlying Java API to 7.1.9.16

#### Fixed
-   Outputting floats in scientific notation with negative-two-digit exponents


### Version 7.1.9.18 - 2024-02-29

#### Changed
-   Upgraded Apache HTTPClient5 library from 5.3 to 5.3.1
-   Updated underlying Java API to 7.1.9.15


### Version 7.1.9.17 - 2024-01-31

#### Fixed
-   Fixed getting user's default schema to support external users


### Version 7.1.9.16 - 2023-12-21

#### Changed
-   Updated underlying Java API to 7.1.9.14


### Version 7.1.9.15 - 2023-12-07

#### Changed
-   Updated underlying Java API to 7.1.9.13


### Version 7.1.9.14 - 2023-12-03

#### Added
-   Support for Connection.getSchema()

#### Changed
-   Updated underlying Java API to 7.1.9.12

#### Fixed
-   Inserting TIMESTAMP column data using string formatted times with fractions of seconds


### Version 7.1.9.13 - 2023-10-24

#### Added
-   Added "disableSnappy" option for JDBC and KiSQL


### Version 7.1.9.12 - 2023-10-17

#### Changed
-   Updated underlying Java API to 7.1.9.10


### Version 7.1.9.11 - 2023-10-10

#### Changed
-   Updated underlying Java API to 7.1.9.9


### Version 7.1.9.10 - 2023-10-05

#### Changed
-   Updated underlying Java API to 7.1.9.8


### Version 7.1.9.9 - 2023-09-17

#### Changed
-   Support more options in WITH OPTIONS on INSERT statements
-   Updated underlying Java API to 7.1.9.7

#### Fixed
-   Bug in DOWNLOAD FILE


### Version 7.1.9.8 - 2023-08-12

#### Changed
-   Updated underlying Java API to 7.1.9.6
-   Better handling when /show/tables returns a blank attribute_index


### Version 7.1.9.7 - 2023-07-31

#### Changed
-   Updated underlying Java API to 7.1.9.5


### Version 7.1.9.6 - 2023-07-26

#### Fixed
-   SET USER and EXECUTE AS USER allow more characters in user's name.


### Version 7.1.9.5 - 2023-06-08

#### Added
-   UUID support

#### Changed
-   Updated underlying Java API

#### Fixed
-   Issue with ingesting Byte column data
-   KiSQL password prompting (on some terminals)


### Version 7.1.9.4 - 2023-05-09

#### Fixed
-   Removed setting of impersonate header when impersonate user is blank


### Version 7.1.9.3 - 2023-04-30

#### Changed
-   Updated underlying Java API


### Version 7.1.9.2 - 2023-04-26

#### Changed
-   Updated underlying Java API


### Version 7.1.9.1 - 2023-04-23

#### Added
-   Added the following connection string options:
    - `ErrorMode` (values: `Permissive`, `Skip`, `Abort`)
    - `FileReadCommentChar`
    - `FileReadDelimiter`
    - `FileReadEscapeChar`
    - `FileReadHasHeader`
    - `FileReadInitialClear`
    - `FileReadLimit`
    - `FileReadNullString`
    - `FileReadQuoteChar`
    - `FileReadSkip`
    - `ImpersonateUser`
    - `UseApproxCountDistinct`

#### Changed
-   Updated underlying Java API


### Version 7.1.9.0 - 2023-03-19

#### Added
-   Added `BypassSslCertCheck` connection string option
-   Added `bypassSslCertCheck` KiSQL option

#### Changed
-   Updated underlying Java API

#### Fixed
-   Support for NULL values in query parameters (for non-multi-head-insert statements)
-   Truncate Strings not handling Unicode characters properly


### Version 7.1.8.7 - 2023-02-17

#### Changed
-   Updated underlying Java API


### Version 7.1.8.6 - 2023-01-27

#### Added
-   Support for `KI_HINT_IGNORE_EXISTING_PK`
-   Added `IgnoreExistingPk` connection string options to make all statements act as
    if `KI_HINT_IGNORE_EXISTING_PK` had been specified
-   Streamlined KiSQL output


### Version 7.1.8.5 - 2023-01-08

#### Added
-   Support for $ style query parameters (e.g., "$1", "$2", etc.)
-   Support for BOOLEAN columns and data

#### Fixed
-   Support for BigDecimal query parameters


### Version 7.1.8.4 - 2022-11-30

#### Changed
-   Updated underlying Java API
-   Reporting of Kinetica `DECIMAL` type as SQL `DECIMAL(18,4)`


### Version 7.1.8.3 - 2022-11-21

#### Added
-   New `DIRECTORY` option for `UPLOAD` and `DOWNLOAD` commands
-   Support for `NoSync` connection string option to override HA Sync Mode

#### Changed
-   `FILE` and `DIRECTORY` are now optional on `UPLOAD` and `DOWNLOAD` commands


### Version 7.1.8.2 - 2022-11-02

#### Added
-   Support for inequalities on indexed columns with key lookup
    (i.e., `KI_HINT_KEY_LOOKUP`)
-   Added the following connection string options (to make all statements act as
    if the associated hint had been specified):
    -  `UseKeyLookup` (for `KI_HINT_KEY_LOOKUP`)
    -  `TruncateStrings` (for `KI_HINT_TRUNCATE_STRINGS`)
    -  `UpdateOnExistingPk` (for `KI_HINT_UPDATE_ON_EXISTING_PK`)

#### Fixed
-   Throw error on Prepare, if table or specified columns don't exist
-   Inserting duplicate PK's in the same batch with `UPDATE_ON_EXISTING_PK` is
    now a warning and not an error


### Version 7.1.8.1 - 2022-10-26

#### Added
-   Support for `UID` and `PWD` connection string options
-   New `CombineResults` connection string option to return a single affected
    rows count when executing multiple commands that all return an affected rows
    count
-   New `FakeTransactions` connection string option to not return an error and
    ignore any transaction calls

#### Fixed
-   Do not attempt to use key lookup when not all shard keys are specified
    (when SK=PK)
-   Query Parameters now retain their types
-   Connection String settings can include special characters using URL-style
    encoding (e.g., `%3b` for semicolon)


### Version 7.1.8.0 - 2022-10-17

#### Added
-   Support for fast record retrieval with `KI_HINT_KEY_LOOKUP`
-   New `DisableMultiheadInsert` setting to route all inserts to the head node
-   Relocation of shaded dependencies
-   Improved reporting of `INSERT` errors
-   BLOB/CLOB support


### Version 7.1.7.7 - 2022-10-11

#### Changed
-   Updated underlying Java API, allowing for better perfomance in high-load
    environments


### Version 7.1.7.6 - 2022-10-07

#### Fixed
-   Issue with thread safety in date/time parsing


### Version 7.1.7.5 - 2022-10-03

#### Changed
-   Updated underlying Java API


### Version 7.1.7.4 - 2022-09-19

#### Changed
-   Targeted Java 8 runtime


### Version 7.1.7.3 - 2022-09-08

#### Changed
-   Default to allowing self-signed certs
-   Materialized views are no longer reported as schemas


### Version 7.1.7.2 - 2022-08-12

#### Added
-   Updated underlying Java API


### Version 7.1.7.1 - 2022-07-25

#### Changed
-   Better caching and reuse of `BulkInserter` object


### Version 7.1.7.0 - 2022-06-15

#### Added
-   KiSQL interactive mode now supports line editing, up arrow to see previous
    commands, etc.
-   Support multiple files for `DOWNLOAD FILE`

#### Changed
-   Improved insert performance
-   Improved error handling


### Version 7.1.6.1 - 2022-02-22

#### Changed
-   Swapped out Log4j dependence for SLF4J


### Version 7.1.6.0 - 2022-01-27

#### Added
-   KiSQL shows abbreviated prompt (i.e., `>`) when continuing a SQL Command, in
    interactive mode
-   Add optional `WITH OPTIONS` for `INSERT` statements to match `LOAD INTO`
    syntax
-   KiSQL commands:
    -   `\columns` (`\u`)
    -   `\indices` (`\i`)
    -   `\meta-test`
    -   `\primarykeys` (`\k`)
    -   `\procedures` (`\p`)
    -   `\schemas` (`\s`)
    -   `\t` (as a shortcut for `\tables`)

#### Changed
-   Changed `DOWNLOAD` syntax to:

        DOWNLOAD FILES <kifs-files>
        INTO <local-path>
        [WITH OPTIONS (<comma_seperated_key_value_list>)]

-   Retrun better errors and warnings from `INSERT`
-   Better handling of `\N` when it is the NULL string and `\` is the escape
    character, when reading CSV files
-   Reduce output for CSV errors in files with extremely long lines

#### Fixed
-   Filtering of Metadata is now case insensitive
-   Better handling of errors reading header line in CSV
-   Better handling of mixed-case filenames


### Version 7.1.5.0 - 2021-10-13

#### Added
-   `UPLOAD` and `DOWNLOAD` commands
-   Single-file executable versions of KiSQL, which can be run anywhere


### Version 7.1.3.0 - 2021-03-09

#### Added
-   KiSQL output of very large and very small DOUBLE and FLOAT values now uses
    scientific notation


### Version 7.1.2.1 - 2021-01-29

#### Changed
-   Java API dependency version to be 7.1.2.2 and above to take
    advantage of recent security related fixes.


### Version 7.1.0.2 - 2020-09-25

#### Added
-   Support for `DisableAutoDiscovery` and `DisableFailover` connection string
    options
-   Support for `--disableAutoDiscovery` and `--disableFailover` KiSQL
    command-line parameter


### Version 7.1.0.0 - 2020-02-03

#### Added
-   Support for `SET SCHEMA` command -- only valid when connected to a 7.1
    Kinetica instance
-   Support for `--schema` KiSQL command-line parameter
-   Support for `schema` parameter on JDBC Connection string
-   Support for `schema` parameter to ODBC


## Version 7.0

### Version 7.0.20.8 - 2023-12-06

#### Changed
-   Updated underlying API version


### Version 7.0.20.7 - 2022-11-30

#### Changed
-   Updated underlying API version


### Version 7.0.20.6 - 2022-10-04

#### Changed
-   Updated underlying API version


### Version 7.0.20.5 - 2022-07-28

#### Added
-   Improved insert performance


### Version 7.0.20.4 - 2022-07-25

#### Fixed
-   Issue with thread over-accumulation when inserting data


### Version 7.0.20.3 - 2022-06-08

#### Changed
-   Updated dependent library versions


### Version 7.0.20.2 - 2022-04-01

#### Changed
-   Better reporting of errors when inserting with prepared statements.


### Version 7.0.20.1 - 2021-01-29

#### Changed
-   Java API dependency version to be 7.0.20.3 and above to take
    advantage of recent security related fixes.


### Version 7.0.20.0 - 2020-11-16

#### Added
-   Added Procedure metadata

#### Fixed
-   Server-side inserts do not waste time parsing on the client


### Version 7.0.19.8 - 2020-10-01

#### Fixed
-   `SET USER` support for external users (with leading "@")


### Version 7.0.18 - 2020-06-05

#### Added
-   Added `META-INF/services/java.sql.Driver`


### Version 7.0.16.2 - 2020-06-02

#### Changed
-   `supportsBatchUpdates()` metadata returns true
-   Trust Store password supports empty environment variable for blank password.


### Version 7.0.16.0 - 2020-05-04

#### Added
-   Added support for multi-line SQL Procedures
-   Added `RowsPerInsertion` connection string parameter
-   Added `\metadata` and `\version` commands to KiSQL

#### Changed
-   Removed support for `password` and `truststorepwd` command-line parameters (and synonyms)
-   Use `KI_PWD` environment variable, and user is prompted if `KI_PWD` is not set
-   Changed `CSVParser` to more closely match ODBC features
-   Updated reported metadata from JDBC Driver


### Version 7.0.15.0 - 2020-05-02

#### Changed
-   Updated Java API version dependency to 7.0.15.1.


### Version 7.0.14.4 - 2020-04-01

#### Fixed
-   Fixed `SslAllowHostMismatch` by now using Java API to do this


### Version 7.0.14.2 - 2020-03-24

#### Changed
-   Added support for `TimeZoneOverride` option to JDBC Connection string
-   Added `--TimeZoneOverride` option to KiSQL to pass this to JDBC
-   Added `--listalltimezones` to KiSQL to output the valid timezones


### Version 7.0.14.0 - 2020-03-18

#### Changed
-   JDBC now returns times in UTC/GMT

#### Fixed
-   KiSQL to use the timezone parameter correctly


### Version 7.0.12.1 - 2020-03-05

#### Changed
-   Updated the Java API version dependency to 7.0.12.1


### Version 7.0.12 - 2019-12-19

#### Added
-   Having a Materialized View under construction will not cause problems when
    getting metadata about other tables

#### Fixed
-   KiSQL now returns a linux status code indicating an error, if running SQL
    from a command-line or file and there is an error

### Version 7.0.9 - 2019-10-31

#### Added
-   Support for `CREATE PROCEDURE`
-   Can now specify a URL as the first parameter on the JDBC Connection String
--  Can specify `http` or `https`, but these are optional
--  Starting with `//` is optional (when `http` or `https` are not specified)
--  May contain a path after the port, including slashes
-   Version info now includes API version and KiSQL version
-   Documented the `--version` option in the KiSQL `--help` text

#### Fixed
-   Escape characters specified in `INSERT FROM FILE` parameters
-   Inserting into a result table
-   Insert was under reporting number of added rows, when the insert took multiple batches
-   Fix for inserting NULL as blank string in CSV for DECIMAL, DATE, DATETIME, TIME, IPV4 and ULONG columns
-   Minor KISQL command-line parameter parsing fixes

### Version 7.0.8 - 2019-09-17

#### Added
-   Added support for `getPrimaryKeys()` and `getIndexInfo`
-   Enhanced support for INSERT from FILE:
--  Support globs to read from multiple files
--  Support default separator from file extension (`.psv` = `|`, `tsv` = `\t`, else `,`)
--  Support for comments in file
--  Support for specifying the string to use for NULL
--  Option to clear table before inserting
--  Option to skip the first N rows
--  Option to limit number rows to insert
--  Support for specifying the quote character
--  Support for specifying the escape character
--  Support error handling modes: Skip, Permissive and Abort
--  Syntax: INSERT INTO employee SELECT * FROM FILE.”<file-name>” {[DELIMITER=’<char>’] [COMMENT=’<string>’] [SKIP=<n>] [LIMIT=<n>] [INITIAL_CLEAR] [QUOTE=’<char>’] [BATCH_SIZE=<n>] [HEADER={Yes|No}] [ESCAPE=’<char>’] [NULL=’<string>’] [ON_ERROR={Permissive|Skip|Abort}]}*


### Version 7.0.7 - 2019-08-13

#### Added
-   Add support for `SETUSER` and related commands.

### Version 7.0.6 - 2019-07-??

#### Added
-   Support for specifying columns for both table and CSV file in INSERT command.
--   E.g., INSERT INTO t(col1, col2) SELECT col3, col4 FROM FILE."/tmp/table.csv";
-   Added DELIMITER support to CSV INSERT command.
--   E.g., INSERT INTO t SELECT * FROM FILE."/tmp/table.csv" DELIMITER='\t';

### Version 7.0.5 - 2019-06-26

#### Added
-   `CombinePrepareAndExecute` setting.

### Version 7.0.4 - 2019-05-29

#### Added
-   Support for `PrimaryURL` in KiSQL and JDBC Driver.

#### Changed
-   Always show warnings.

### Version 7.0.3.? - 2019-05-07

#### Changed
-   Updated connection error message (and others) to include more info.
-   Changed the dependent Java API to be 7.0.3
    to pick up latest changes around high availability
    failover support.

### Version 7.0.3.0 - 2019-05-02

#### Added
-   Added `LIMIT` parameter to support limiting the maximum number of rows returned by a query.
-   Added KISQL `--connectionstring` parameter.

#### Fixed
-   Support for truststore parameter.
-   INSERT and Display of BYTE columns with NULL.

#### Changed
-   JDBC now returns an error if unable to connect to GPUdb initially.
-   KISQL now supports Unix-like parameters with double hyphens.
-   KISQL now supports boolean parameters without values (default: true)
-   KISQL now formats output with CR/LF better.
-   Updated logging

### Version 7.0.2.0 - 2019-04-15

#### Added
-   Support for clearing additional tables related to the paging table.
-   Support for Multi-head INSERT.
-   Support for INSERT from CSV files.
-   Support for Java 7.
-   Support for Java 10.

### Version 7.0.0.0 - 2019-01-31
-   Version release
