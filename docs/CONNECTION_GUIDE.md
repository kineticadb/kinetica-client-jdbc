# Kinetica JDBC Connection Guide

Everything you can put in a connection string: how to authenticate, how to tune
behaviour, and working examples for the tools people actually connect with.

| | |
|---|---|
| Driver class | `com.kinetica.jdbc.Driver` |
| URL prefix | `jdbc:kinetica:` |
| Requires | Java 11 or later |

## Contents

- [Getting connected](#getting-connected)
- [The connection URL](#the-connection-url)
- [Authentication](#authentication)
  - [Choosing a method](#choosing-a-method)
  - [Username and password](#username-and-password)
  - [A token you already have](#a-token-you-already-have)
  - [Service accounts](#service-accounts)
  - [Key-pair service identity](#key-pair-service-identity)
  - [Browser sign-in](#browser-sign-in)
  - [Microsoft Entra ID](#microsoft-entra-id)
  - [Okta](#okta)
  - [An external command](#an-external-command)
  - [Your own code](#your-own-code)
  - [Token caching](#token-caching)
- [Parameter reference](#parameter-reference)
- [Statements the driver carries out itself](#statements-the-driver-carries-out-itself)
  - [Key lookup](#key-lookup)
  - [Loading a local file](#loading-a-local-file)
  - [Uploading and downloading KiFS files](#uploading-and-downloading-kifs-files)
  - [Session statements](#session-statements)
- [Recipes](#recipes)
- [Troubleshooting](#troubleshooting)

## Getting connected

Add the driver jar to your application or tool, then open a connection. The
driver registers itself, so no `Class.forName` call is needed on Java 11 or later.

```java
Connection c = DriverManager.getConnection(
        "jdbc:kinetica://kinetica.example.com:9191;UID=alice;PWD=secret");
```

In a graphical tool, set the driver class to `com.kinetica.jdbc.Driver`, add the
jar, and paste the URL into the JDBC URL field.

> **Keep it on one line.** A connection string is a single line. Examples in this
> guide are shown unwrapped for that reason — if you copy one out of a wrapped
> document, the line breaks and indentation become part of a value and the
> connection fails in ways that do not name the cause.

## The connection URL

Two forms work. Both take the same `;name=value` parameters after the server address.

**Host and port** — assumes `http`. The simplest form, and the right one for a
plain connection.

```
jdbc:kinetica://kinetica.example.com:9191;UID=alice;PWD=secret
```

**Explicit URL** — required whenever the address is not plain `http` on a bare
host: HTTPS, a path such as a reverse proxy's `/gpudb`, or a comma-separated list
of cluster URLs for failover.

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;UID=alice;PWD=secret
```

**High availability** — `PrimaryURL` names the cluster the driver returns to once
it is reachable again. `FailoverOrder` accepts `sequential` or `random`.

```
jdbc:kinetica://URL=https://a.example.com:8082/gpudb,https://b.example.com:8082/gpudb;PrimaryURL=https://a.example.com:8082/gpudb;FailoverOrder=sequential;UID=alice;PWD=secret
```

## Authentication

Three settings describe how you authenticate, and they are independent of one another:

| Setting | Answers | Values |
|---|---|---|
| `AuthMethod` | How the credential is presented | `password`, `oauth` |
| `OAuthGrant` | How a token is obtained | `client_credentials`, `authorization_code`, `jwt-bearer` |
| `AuthProvider` | Whose vocabulary you are using | `entra`, `okta`, `command` |

Everything else authentication needs goes in the `Auth.` namespace —
`Auth.issuer`, `Auth.clientId` and so on.

You usually need fewer of these than you expect. `AuthMethod` defaults to
`password`, so an ordinary connection sets none of them. `AuthProvider` is
inferred whenever you use a vendor's own parameter names, so an Entra or Okta
connection does not name it either.

### Choosing a method

| If | Use |
|---|---|
| A person is at a keyboard | [Browser sign-in](#browser-sign-in) |
| An application or scheduled job runs unattended | [Service accounts](#service-accounts) |
| The same, but you would rather not store a secret | [Key-pair service identity](#key-pair-service-identity) |
| Something else already obtained a token | [Token pass-through](#a-token-you-already-have) |
| A CLI or credential helper already prints tokens | [External command](#an-external-command) |
| You use internal Kinetica accounts | [Username and password](#username-and-password) |

### Username and password

The default. Nothing to configure beyond the credentials themselves.

```
jdbc:kinetica://kinetica.example.com:9191;UID=alice;PWD=secret
```

Most tools also expose separate user and password fields; those work too, and
take precedence over values in the URL.

### A token you already have

When another part of your system obtains the token, hand it over directly. There
is no flow to run, so no grant is named.

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;AuthMethod=oauth;Auth.token=eyJhbGciOi...;TokenNameClaim=preferred_username
```

Two older spellings remain supported and behave identically, for tools that only
expose a user and password field:

```
jdbc:kinetica://host:9191;OAuthToken=eyJhbGciOi...
jdbc:kinetica://host:9191;UID=ki_oauth_token;PWD=eyJhbGciOi...
```

The token is used as given. When it expires the connection has to be made again,
since there is nothing for the driver to renew it from.

### Service accounts

For applications, ETL jobs, connection pools — anything running without a person
present. The driver obtains a token itself and renews it as needed.

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;AuthMethod=oauth;OAuthGrant=client_credentials;Auth.issuer=https://idp.example.com;Auth.clientId=kinetica-etl;Auth.clientSecret=s3cret;Auth.scope=api://kinetica/.default
```

| Parameter | Required | Notes |
|---|---|---|
| `Auth.issuer` | yes | Your provider's URL. The driver discovers its endpoints from this. |
| `Auth.clientId` | yes | The client registration to authenticate as. |
| `Auth.clientSecret` | yes | Its secret. |
| `Auth.scope` | usually | What is being requested. Space-separated if more than one. |

### Key-pair service identity

The same unattended case as above, but the client proves who it is by signing a short-lived
assertion with a private key rather than presenting a shared secret. Nothing replayable is
stored, and the key never leaves the host.

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;AuthMethod=oauth;OAuthGrant=jwt-bearer;Auth.issuer=https://idp.example.com;Auth.clientId=kinetica-svc;Auth.privateKeyFile=/etc/kinetica/svc-key.pem;Auth.scope=api://kinetica/.default
```

| Parameter | Required | Notes |
|---|---|---|
| `Auth.privateKeyFile` | yes | PEM file holding an **unencrypted PKCS#8** private key (RSA). |
| `Auth.clientId` | yes | Identifies the client the assertion is signed for. |
| `Auth.keyId` | sometimes | Sets the assertion's `kid` header. Some providers will not find the key without it. |
| `Auth.issuer` | yes | Or `Auth.tokenEndpoint`. |

If your key file begins `-----BEGIN RSA PRIVATE KEY-----` it is PKCS#1, which the driver cannot
read. Convert it once:

```
openssl pkcs8 -topk8 -nocrypt -in key.pem -out key-pkcs8.pem
```

Passphrase-protected keys are not supported; protect the file with permissions instead.

> **This is not the same as certificate credentials.** Some providers &mdash; Microsoft Entra ID
> among them &mdash; authenticate a service principal with a signed JWT sent a different way, as
> `client_assertion` alongside the client credentials grant. That is a separate mechanism and is
> not yet supported. Use a client secret for Entra service principals for now.

### Browser sign-in

The driver opens your identity provider's sign-in page, catches the response on a
loopback address, and exchanges it for a token. The token identifies *you*, so the
audit trail names the person rather than the application.

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;AuthMethod=oauth;OAuthGrant=authorization_code;Auth.issuer=https://idp.example.com;Auth.clientId=kinetica-jdbc;Auth.scope=openid profile
```

Leave the tool's username and password fields empty — you sign in on the
provider's page, not in the tool.

**What to register with your provider**

- A **public client** (no secret). The driver uses PKCE, which is what protects
  the exchange; a secret shipped inside a desktop tool protects nothing.
- A redirect URI of `http://localhost` under the native or desktop application
  type. The driver picks a free port each time.

**When there is no browser** — on a headless host the driver prints the sign-in
URL instead of opening anything, and includes it in the error if nothing completes
in time. Set `Auth.openBrowser=false` to skip the launch attempt entirely.

| Parameter | Default | Notes |
|---|---|---|
| `Auth.browserTimeoutSeconds` | 300 | How long to wait for the sign-in. Generous because it bounds a person. |
| `Auth.openBrowser` | true | `false` prints the URL instead of launching a browser. |
| `Auth.redirectPort` | any free port | Set only if your provider requires an exact registered port. |

### Microsoft Entra ID

Use the three values the Entra portal gives you. The driver works out the issuer,
the scope, and which claim carries the user name.

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;AuthMethod=oauth;OAuthGrant=authorization_code;Auth.tenantId=63a58ffd-6b1b-4280-841c-512709a3f7c3;Auth.clientId=00000000-0000-0000-0000-000000000000;Auth.applicationIdUri=api://00000000-0000-0000-0000-000000000000
```

Switching the same deployment to a service account changes one word:

```
...;OAuthGrant=client_credentials;Auth.tenantId=...;Auth.clientId=...;Auth.clientSecret=...;Auth.applicationIdUri=api://...
```

| Parameter | From the portal |
|---|---|
| `Auth.tenantId` | Directory (tenant) ID |
| `Auth.clientId` | Application (client) ID |
| `Auth.applicationIdUri` | Application ID URI of the Kinetica registration |
| `Auth.authorityHost` | Only for sovereign clouds, e.g. `https://login.microsoftonline.us` |

### Okta

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;AuthMethod=oauth;OAuthGrant=authorization_code;Auth.oktaDomain=dev-12345.okta.com;Auth.clientId=0oa1b2c3d4e5f6g7h8i9;Auth.scope=openid profile
```

Add `Auth.authServerId` when you use a custom authorization server rather than the
org default. Getting this wrong is the usual cause of an Okta connection failing
to find its endpoints.

### An external command

If you already have a tool that prints a token, use it. The driver runs the
command and reads the token from its output.

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;AuthMethod=oauth;AuthProvider=command;Auth.command=az account get-access-token --resource api://kinetica --query accessToken -o tsv
```

No grant is named: the command is how the token is obtained. Set
`Auth.commandTimeoutSeconds` (default 60) if it takes longer than a minute. A
command that prompts for input will never finish.

> **Treat the connection string as trusted input.** The command runs with the
> privileges of the process holding the connection. An application that assembles
> connection strings from user input must never let that input reach `Auth.command`.

### Your own code

For anything the driver does not cover, supply a class that returns a token. It
needs a public no-argument constructor.

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;AuthMethod=oauth;AuthPluginClass=com.acme.KineticaTokenProvider
```

Caching and renewal are handled for you; the class only has to obtain a
credential. Contact Kinetica for the current interface, which is not yet covered
by compatibility guarantees.

### Token caching

Acquired tokens are held in memory and shared across connections in the same
application, keyed by the full identity behind them. This is what stops a tool
that opens several connections per action from signing you in several times.

| Value | Behaviour |
|---|---|
| `memory` | Default. Shared for the life of the application. |
| `none` | Authenticate on every connection. With browser sign-in this means a window each time. |

A cached token is retired shortly before it expires, so one handed to you never
dies mid-request.

When a token expires and the driver holds a refresh token for it, it renews quietly rather than
authenticating again. For browser sign-in that is the difference between a silent renewal and
another sign-in window. Renewal happens as a connection is opened, so a tool that opens
connections regularly benefits most; if a refresh token has been revoked the driver simply
authenticates again.

> **Server side.** Token-based authentication requires Kinetica to be fronted by a
> proxy that validates the token and identifies the user — the database does not
> verify tokens itself. Your administrator configures this once. Until it is in
> place, a correctly obtained token will still be refused.

## Parameter reference

Names are case-insensitive, and whitespace around `;` and `=` is ignored.
Unrecognised names are ignored rather than rejected.

### Connection

| Parameter | Default | Purpose |
|---|---|---|
| `URL` | — | Server URL, or a comma-separated list for failover. Required for HTTPS or a path. |
| `PrimaryURL` | — | Cluster that failover returns to once reachable. |
| `Schema` | — | Default schema for unqualified table names. |
| `UID` | — | User name. |
| `PWD` | — | Password. |
| `ImpersonateUser` | — | Run statements as another user. Requires impersonation rights. |
| `SessionId` | — | Session for SQL `#name` temp tables, shared by connections that pass the same id: letters, digits and `-` only, as in a UUID. The caller drops it with `/drop/session`; closing the connection does not. Without it, each connection has its own session, dropped when it closes. |
| `FailoverOrder` | — | `sequential` or `random`. |
| `FailbackPollInterval` | -1 | Seconds between checks for the primary returning. |
| `DisableFailover` | false | Never move to another cluster. |
| `DisableAutoDiscovery` | false | Do not look up other cluster members. |

### Authentication

| Parameter | Default | Purpose |
|---|---|---|
| `AuthMethod` | password | `password` or `oauth`. |
| `OAuthGrant` | — | `client_credentials`, `authorization_code` or `jwt-bearer`. Omit to supply a token yourself. |
| `AuthProvider` | inferred | `entra`, `okta` or `command`. |
| `AuthPluginClass` | — | Your own credential class. |
| `OAuthTokenCache` | memory | `memory` or `none`. |
| `TokenNameClaim` | sub | Which claim in the token carries the user name. |
| `OAuthToken` | — | Older spelling of `Auth.token`. |
| `Auth.issuer` | — | Identity provider URL. A metadata URL is accepted too. |
| `Auth.clientId` | — | Client registration. |
| `Auth.clientSecret` | — | Its secret, for confidential clients. |
| `Auth.scope` | — | Requested scopes, space-separated. |
| `Auth.resource` | — | What the token is for. `Auth.applicationIdUri` is an alias. |
| `Auth.token` | — | A token you already hold. |
| `Auth.tenantId` | — | Entra directory ID. |
| `Auth.authorityHost` | — | Entra sovereign cloud host. |
| `Auth.oktaDomain` | — | Okta org domain. |
| `Auth.authServerId` | default | Okta custom authorization server. |
| `Auth.authorizationEndpoint` | discovered | Set only when discovery is unavailable. |
| `Auth.tokenEndpoint` | discovered | Set only when discovery is unavailable. |
| `Auth.privateKeyFile` | — | PEM file with an unencrypted PKCS#8 private key, for `jwt-bearer`. |
| `Auth.keyId` | — | Sets the assertion's `kid` header. |
| `Auth.command` | — | Command printing a token. |
| `Auth.commandTimeoutSeconds` | 60 | How long to wait for it. |
| `Auth.browserTimeoutSeconds` | 300 | How long to wait for a sign-in. |
| `Auth.openBrowser` | true | `false` prints the URL instead. |
| `Auth.redirectPort` | any free | Fixed callback port. |
| `Auth.timeoutSeconds` | 30 | Per-request timeout when talking to the provider. |

`OAuthGrant` also accepts `device_code`, `refresh_token` and `token-exchange`. These are
reserved and currently rejected with a message naming the alternatives.

### TLS

| Parameter | Default | Purpose |
|---|---|---|
| `SslCACertPath` | — | Trust store holding your CA certificate. |
| `SslCACertPassword` | — | Its password. |
| `BypassSslCertCheck` | true | Skip certificate validation. |
| `SslAllowHostMismatch` | false | Accept a certificate whose host name does not match. |
| `TrustedStorePath` | — | Older spelling of `SslCACertPath`. |

> **Check this one before production.** `BypassSslCertCheck` defaults to `true`,
> so certificates are *not* validated unless you set it to `false`. Set it
> explicitly and supply `SslCACertPath` for any deployment carrying real data.

### Timeouts and retries

| Parameter | Default | Purpose |
|---|---|---|
| `Timeout` | -1 | Statement execution limit, **in minutes**. `0` means no limit. |
| `initialConnectionTimeoutSeconds` | -1 | How long to wait when first reaching a cluster. |
| `ServerConnectionTimeoutSeconds` | -1 | Socket timeout on an established connection. |
| `MaxRetries` | -1 | Retries per failed request. |

`-1` leaves the built-in default in place. Note that `Timeout` is in minutes while
`Statement.setQueryTimeout()` is in seconds; the driver converts between them.

### Query behaviour

| Parameter | Default | Purpose |
|---|---|---|
| `RowsPerFetch` | 10000 | Rows retrieved per round trip. |
| `Limit` | -1 | Cap on rows returned. |
| `ReadOnly` | false | Reject statements that would modify data. |
| `TimeZoneOverride` | — | Time zone for date and time values. |
| `TTL` | 20 | Minutes a created table survives. |
| `PagingTableTtl` | 20 | Minutes a result-paging table survives. |
| `ParallelExecution` | true | Execute across ranks in parallel. |
| `PlanCache` | true | Reuse query plans. |
| `ResultsCaching` | true | Reuse results. |
| `CostBasedOptimization` | true | Cost-based planning. |
| `RuleBasedOptimization` | true | Rule-based planning. |
| `SsqOptimization` | true | Scalar subquery optimisation. |
| `DistributedJoins` | true | Allow joins across ranks. |
| `UseApproxCountDistinct` | false | Approximate `COUNT(DISTINCT)`. |
| `UseKeyLookup` | false | Answer a `SELECT` that pins a table's key from the rank holding the row; see [Key lookup](#key-lookup). |
| `FakeTransactions` | false | Accept transaction calls without effect, for tools that require them. |

### Writing data

| Parameter | Default | Purpose |
|---|---|---|
| `RowsPerInsertion` | 10000 | Batch size for inserts. |
| `DisableMultiheadInsert` | false | Send all inserts through the head node. |
| `IgnoreExistingPk` | false | Skip rows whose primary key exists. |
| `UpdateOnExistingPk` | false | Update rows whose primary key exists. |
| `TruncateStrings` | false | Truncate rather than reject oversized strings. |
| `NoSync` | false | Do not wait for replication to settle. |
| `Replication` | — | Replication mode for created tables. |
| `ValidateChange` | false | Validate column changes. |
| `ErrorMode` | — | Ingest error handling: `permissive`, `skip` or `abort`. |

### Loading files

Defaults for `INSERT INTO ... SELECT ... FROM FILE`, which reads a file on the
client; see [Loading a local file](#loading-a-local-file). Each can be said
again in the statement's own `WITH OPTIONS`, which wins.

| Parameter | Default | Purpose |
|---|---|---|
| `FileReadHasHeader` | false | First row holds column names. Unset, the driver reads the first row as a header when it looks like one. |
| `FileReadDelimiter` | — | Field separator. |
| `FileReadQuoteChar` | `"` | Quote character. |
| `FileReadEscapeChar` | — | Escape character. |
| `FileReadCommentChar` | `#` | Comment marker. |
| `FileReadNullString` | `\N` | Text meaning NULL. |
| `FileReadSkip` | 0 | Rows to skip. |
| `FileReadLimit` | 2147483647 | Maximum rows to read. |
| `FileReadInitialClear` | false | Empty the table first. |

### Logging

| Parameter | Default | Purpose |
|---|---|---|
| `LogLevel` | off | `trace`, `debug`, `info`, `warn`, `error`. |
| `LogPath` | — | Directory for `KineticaJDBC.log`. |
| `DisableSnappy` | false | Disable Snappy compression. |

## Statements the driver carries out itself

Most SQL goes to the server as written. A few statement shapes are recognized
by the driver and carried out on the client, either because the server cannot
do them (a file on your machine) or because the client can do them without the
SQL engine (a lookup by key). Each is matched on the statement's text before it
is sent; a statement that does not match goes to the server as it is. Hints are
words anywhere in the statement, a comment included, so
`/* KI_HINT_KEY_LOOKUP */` works in a tool that cannot set a parameter.

### Key lookup

The server answers a `SELECT` from its head rank: it plans the statement, asks
the worker ranks for the rows and sends them back. A `SELECT` that pins a
table's shard key to a value needs none of that: the key says which rank holds
the row, and the driver asks that rank directly, skipping the head rank and the
SQL engine. It is off by default, and turned on for a connection with
`UseKeyLookup=true` or for one statement with the `KI_HINT_KEY_LOOKUP` hint.

```sql
SELECT * FROM trades WHERE symbol = 'KIN'                    -- shard key: a lookup
SELECT price, qty FROM trades WHERE symbol = 'KIN' AND qty > 100
SELECT * FROM positions WHERE book = ? AND day = ?           -- bound values work too
```

What is recognized: a projection of `*` or plain column names, one table, and
an optional `WHERE` that is a conjunction of comparisons (`=`, `<`, `>`, `<=`,
`>=`) between a column and a literal, `TRUE`/`FALSE`, or a bound parameter
(`?` or `$1`). Within that shape, the lookup is used when:

- the table is replicated, in which case any such `WHERE` qualifies; or
- every shard-key column is pinned with `=`, and the remaining comparisons are
  on primary-key columns or columns with an attribute index. On Kinetica
  7.2.2.5 or later any column may be compared, and the `WHERE` may be left out
  altogether to read the whole table.

A named column list, rather than `*`, needs Kinetica 7.2.2.5 or later. A
statement that falls outside this, an `ORDER BY`, a join, an `OR`, a column
restricted twice, an inequality on a shard key, runs through the server as
usual, and the reason is left as a warning on the `Statement`
(`getWarnings()`, "Key-lookup not used on this query ..."), so a query
expected to be quick can be checked. A connection with a default catalog set
(`SET CATALOG`) leaves every read to the server, since only it resolves names
there.

### Loading a local file

```sql
INSERT INTO trades SELECT * FROM FILE."/data/trades.csv"
INSERT INTO trades (sym, qty) SELECT ticker, size FROM FILE."/data/*.psv"
INSERT INTO trades SELECT * FROM FILE."t.csv" WITH OPTIONS (HEADER = true, LIMIT = 100)
```

The server cannot read a file on your machine. The driver reads it and sends
the rows to the worker ranks, as a multi-head insert does, so a large file
loads at ingest speed rather than as a long `INSERT`. The path may be a glob
over one directory (`*.psv`, `part-?.csv`), and every file it matches is read.
A relative path is relative to the application's working directory. The
`INSERT` may name the table's columns and the `SELECT` the file's, and the two
lists together say which field goes where; `SELECT *` takes the file's columns
in order, matched by name when the file has a header.

Every field is read as text and converted to its column's type on the way in.
The first line of each file is taken as a header when `FileReadHasHeader` says
so, or when it looks like one: names only, no quotes, and no number in a column
that is not text. `KI_HINT_HAS_HEADER` and `KI_HINT_NO_HEADER` settle it for
one statement. A header entry may be `name|type`.

The `WITH OPTIONS (...)` clause takes these, overriding the connection's
`FileRead*` parameters for the statement. Names are case-insensitive and may be
written with spaces or underscores; a value is a number, a word or a quoted
string.

| Option | Meaning |
|---|---|
| `DELIMITER` | The field separator. Unset, taken from the file's extension, `\|` for `.psv` and a tab for `.tsv`, and otherwise a comma |
| `QUOTE` | The quote character, `"` by default |
| `ESCAPE` | The escape character |
| `COMMENT` | A line starting with this is skipped |
| `HEADER` | Whether the first line names the columns |
| `NULL` | The text that stands for a null; `''` for an empty field |
| `SKIP` | Rows passed over at the start of each file, after its header |
| `LIMIT` | The most rows to read across every file matched |
| `INITIAL CLEAR` | Empty the table before loading |
| `BATCH SIZE` | Rows sent to a worker at a time |
| `ON ERROR` | `abort`, `skip` or `permissive`, as `ErrorMode`; for a file the default is `skip` unless `ErrorMode` is set |
| `TRUNCATE STRINGS`, `IGNORE EXISTING PK`, `UPDATE ON EXISTING PK` | As the connection parameters of the same names |

The same batch, error and key options apply to a multi-row
`INSERT ... VALUES`, where the driver also routes rows to the workers itself.
`CREATE TABLE ... AS SELECT ... FROM FILE` is not supported: create the table
first, then load it.

Set the environment variable `KI_EXTERNAL_FILES_DIRECTORY` on the client to
confine every local path, for file loads and for uploads and downloads below,
to that directory: a path outside it, after resolving `..`, is refused. An
application that builds statements from user input should set it.

### Uploading and downloading KiFS files

```sql
UPLOAD FILE '/data/trades.csv' INTO 'data'
UPLOAD FILES '/data/a.csv', '/data/b.csv' INTO '~/incoming'
UPLOAD DIRECTORY '/data/2026' INTO 'data'
DOWNLOAD FILE 'data/trades.csv' INTO '/tmp/'
DOWNLOAD DIRECTORY 'data/2026' INTO '/tmp/2026'
```

Both move files between the client and KiFS, the server's file system, which
the server's own file-loading statements read as `kifs://` paths. A KiFS name
here is written without that prefix: a directory such as `data`, or `~` and
`~/dir` for the user's home directory, which must already exist for an
upload. The local side is a quoted path or a comma-separated list of them; a
pattern such as `'/data/*.csv'` is expanded on the client, and one that
matches nothing is an error. `FILE`, `FILES` and `DIRECTORY` (or `DIR`) say
what the names are; left out on a `DOWNLOAD`, several names are files, and one
name is a file when it has a `/` inside it and a directory otherwise. The
update count is the number of files moved.

A local path on an `UPLOAD`, and the destination of a `DOWNLOAD`, are subject
to `KI_EXTERNAL_FILES_DIRECTORY` as file loads are. A large file goes up in
parts, so its size is bounded by KiFS, not by one request.

### Session statements

Four statements say what the connection is rather than asking the server
anything, so the driver carries them out and sends nothing. Each counts as one
row updated.

```sql
SET USER alice                         -- act as alice from now on
EXECUTE AS USER alice                  -- the same thing, spelled the other way
EXECUTE AS USER alice WITH NO REVERT   -- and give up the right to come back
REVERT                                 -- step back to the user before
SET USER                               -- with no name, the same as REVERT
SET SCHEMA sales                       -- resolve bare table names here
SET CURRENT SQLID = 'sales'            -- the same thing
SET SCHEMA                             -- with no name, back to the default
SET CATALOG remote                     -- resolve bare names in a federated catalog
SET CATALOG KINETICA                   -- or with no name: back to the local catalog
```

**Acting as another user.** `SET USER` and `EXECUTE AS USER` (also `EXEC AS
USER`) send every later request with the `KINETICA_IMPERSONATE` header, which
the server reads as "do this as that user". Whether that is allowed is the
server's decision, and a user it does not know makes the next statement fail.
The name may be bare or quoted, with or without `=`. The users stack: a second
`EXECUTE AS USER` nests, and each `REVERT` steps back one. The bottom of the
stack is the connection's `ImpersonateUser`, which `REVERT` comes back to, or
the connection's own user when none is set. After `WITH NO REVERT`, any
`REVERT` fails with "May not revert user after WITH NO REVERT" for the life of
the connection.

**Schema and catalog.** `SET SCHEMA` does what the `Schema` parameter and
`Connection.setSchema()` do, and `SET CATALOG` what `Connection.setCatalog()`
does; they exist for tools that can only send SQL. Changing any of these drops
the table metadata the driver has cached, since names may now resolve
differently.

## Recipes

### DBeaver, DataGrip and similar tools

- Driver class `com.kinetica.jdbc.Driver`; add the driver jar.
- Paste the whole connection string into the JDBC URL field, on one line.
- For browser sign-in, leave the username and password fields **empty**.
- Expect one browser window per connection attempt, not one per connection — the
  tool opens several, and they share the token.
- `Auth.` parameters do not appear in the driver-properties list; they go in the
  URL. `AuthMethod` and `OAuthGrant` do appear, with dropdowns.

### A connection pool

Use a service account so no interaction is possible, and leave caching at its
default so the pool authenticates once rather than per connection.

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;AuthMethod=oauth;OAuthGrant=client_credentials;Auth.issuer=https://idp.example.com;Auth.clientId=kinetica-app;Auth.clientSecret=s3cret;Auth.scope=api://kinetica/.default;RowsPerFetch=50000
```

### A scheduled job or CI runner

No browser exists, so either use a service account as above, or reuse the
credential helper the environment already has.

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;AuthMethod=oauth;AuthProvider=command;Auth.command=gcloud auth print-identity-token
```

### Bulk loading

```
jdbc:kinetica://URL=https://kinetica.example.com:8082/gpudb;UID=loader;PWD=secret;RowsPerInsertion=50000;NoSync=true;ErrorMode=skip
```

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Connection hangs, no error | Usually a browser that did not open. Set `Auth.browserTimeoutSeconds=60` so it fails quickly; the error then carries the sign-in URL to paste manually. |
| Hangs, and no browser ever appears | A headless or remote session. Set `Auth.openBrowser=false` and use the printed URL. |
| `Invalid parameter: redirect_uri` | Your provider has no loopback redirect registered. Add `http://localhost` under the native or desktop application type. |
| Sign-in succeeds, connection still refused | The token is fine; the server is not yet configured to accept it. Ask your administrator whether the validating proxy is in place. |
| `Invalid property value` | Whitespace or a line break inside a value, usually from a wrapped copy-paste. Put the string on one line. |
| Connects, but the user name looks wrong | Set `TokenNameClaim` to the claim your provider uses — commonly `preferred_username`, `upn` or `email`. Entra and Okta connections set this for you. |
| A browser window per connection | `OAuthTokenCache` is set to `none`. Remove it. |
| Signed in again after about an hour | Your provider did not return a refresh token. For an interactive sign-in, add `offline_access` to `Auth.scope`. |
| `holds a PKCS#1 key` | Convert it: `openssl pkcs8 -topk8 -nocrypt -in key.pem -out key-pkcs8.pem`. |
| Anything else | Set `LogLevel=debug` and `LogPath` to a writable directory, then reproduce. |
