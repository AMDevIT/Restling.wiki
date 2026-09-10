# Ownership and disposal

Restling distinguishes borrowed resources from resources it owns.

- Default and builder-created `RestlingClient` instances own their generated context.
- A client receiving an existing `HttpClientContext` borrows it unless `RestlingClientContextOwnership.Owned` is selected.
- `DisposeContext` remains a compatibility alias for that choice.
- `HttpClientContextOwnership` independently controls `HttpClient` and `HttpMessageHandler` disposal.
- A builder-created context owns its `HttpClient`.
- A handler supplied by the caller is borrowed by default; internally created handlers are owned.
- Alternative request transports created for proxy overrides are owned by the context.

```csharp
HttpClientContext context = builder.Build();
using (RestlingClient client = new(context))
{
    await client.GetAsync(uri);
}

// context remains available because the client borrowed it.
```

Do not dispose a shared context while another client is using it. Choose handler ownership explicitly when the handler is
shared with other `HttpClient` instances.
