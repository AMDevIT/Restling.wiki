# Cookie persistence

Install the optional `Restling.Storage.Json` or `Restling.Storage.Relational` package when cookies must survive process
restarts. Both providers implement `ICookiesStorageProvider` and own the live cookie jar attached to Restling transports.

## JSON provider

```csharp
JsonCookieStorageOptions options = new()
{
    FilePath = cookieFilePath,
    AutoSave = true
};

JsonCookieStorageProvider storage = new(options);
HttpClientContextBuilder builder = new();
builder.AddCookieStorageProvider(storage);
```

Changes are coalesced for three seconds, unchanged snapshots are skipped, and replacement is atomic. `SaveAsync` flushes
immediately; orderly disposal flushes pending changes. A process crash can lose the current pending interval.

Plain JSON is suitable only for non-sensitive cookies. Encrypted JSON uses AES-256-GCM with a random DEK protected by an
application-supplied `IDataEncryptionKeyProtector`. The protecting key must remain in platform secure storage and is never
stored unprotected in the JSON file.

## SQLite provider

```csharp
SqliteCookieStorageOptions options = new()
{
    FilePath = databasePath,
    EncryptionMode = SqliteCookieEncryptionMode.Application,
    DataEncryptionKeyProtector = keyProtector
};

SqliteCookieStorageProvider storage = new(options);
```

`None` stores ordinary relational cookie columns. `Application` stores an HMAC-SHA-256 blind index and AES-256-GCM
authenticated payloads. The database records its schema version and mode; opening it with another mode fails instead of
silently migrating it.

Application encryption protects cookie values and metadata against offline disclosure and detects row tampering. It is not
whole-database encryption: schema, row counts, approximate sizes, updates, file structure, rollback, and deletion remain
observable. Use file permissions or full-database encryption when those properties matter.
