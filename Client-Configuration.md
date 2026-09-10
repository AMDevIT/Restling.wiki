# Client configuration

`HttpClientContextBuilder` configures the `HttpClient`, handler, headers, cookies, codecs, proxy, timeout, and optional
cookie storage used by a `RestlingClient`.

```csharp
HttpClientContextBuilder builder = new();
builder.AddUserAgent("MyApp/1.0")
       .AddDefaultHeader("X-App-Version", "1.0.0")
       .AddAuthenticationHeader("Bearer", accessToken)
       .SetTimeout(TimeSpan.FromSeconds(30));

using RestlingClient client = new(builder);
```

When no handler is supplied, `Build()` creates a `SocketsHttpHandler` with cookies enabled and automatic redirects disabled.
Use `ConfigureHandler` for native handler settings, or `AddHandler` to supply an existing handler.

## Builder operations

| Area | Methods |
| --- | --- |
| User agent | `AddUserAgent` |
| Default headers | `AddDefaultHeader`, `RemoveDefaultHeader`, `ClearDefaultHeaders` |
| Authentication | `AddAuthenticationHeader`, `RemoveAuthenticationHeader` |
| Timeout | `SetTimeout` |
| Handler | `AddHandler`, `ConfigureHandler` |
| Proxy | `AddProxy`, `AddRequestHandlerFactory` |
| Content codecs | `AddCodec` |
| Cookie container | `AddCookieContainer`, `ClearCookieContainer` |
| Individual cookies | `AddCookie`, `AddCookies`, `RemoveCookie`, `RemoveCookies`, `ClearCookies` |
| Cookie provider | `AddCookieStorageProvider` |

## Logging

Pass an `ILogger` to the client. `EnableVerboseLogging` controls detailed trace logging and defaults to `true`. Disable it
when request URIs, authentication headers, custom headers, or serialized payloads could contain sensitive data.

## Lifetime and disposal

A client created with its default constructor or a builder owns the generated context. A client receiving an existing context
borrows it by default:

```csharp
HttpClientContext sharedContext = builder.Build();
using (RestlingClient client = new(sharedContext))
{
    await client.GetAsync(uri);
}

// sharedContext remains available.
```

Select `RestlingClientContextOwnership.Owned` when the client should dispose the supplied context. `DisposeContext` remains a
Boolean compatibility alias. `HttpClientContextOwnership` independently controls `HttpClient` and handler disposal; supplied
handlers are borrowed by default, while builder-created transports are owned.
