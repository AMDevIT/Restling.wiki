# Client Configuration

`HttpClientContextBuilder` configures the `HttpClient`, handler, headers, cookies, and timeout used by a `RestlingClient`.

## Basic configuration

```csharp
using AMDevIT.Restling.Core;
using AMDevIT.Restling.Core.Network.Builders;

HttpClientContextBuilder builder = new();

builder.AddUserAgent("MyApp/1.0")
       .AddDefaultHeader("X-App-Version", "1.0.0")
       .AddAuthenticationHeader("Bearer", accessToken)
       .SetTimeout(TimeSpan.FromSeconds(30));

RestlingClient client = new(builder);
```

The builder is mutable and its methods return the same instance for chaining.

## Handlers

When no handler is supplied, `Build()` creates a `SocketsHttpHandler` with cookies enabled and automatic redirects disabled.

Configure the automatically created handler:

```csharp
builder.ConfigureHandler(handler =>
{
    if (handler is SocketsHttpHandler socketsHandler)
    {
        socketsHandler.AllowAutoRedirect = true;
        socketsHandler.PooledConnectionLifetime = TimeSpan.FromMinutes(5);
    }
});
```

Or supply a handler directly:

```csharp
SocketsHttpHandler handler = new()
{
    AllowAutoRedirect = false,
    UseCookies = true
};

builder.AddHandler(handler, diposeHandler: true);
```

The parameter is currently named `diposeHandler` in the public API. When it is `true`, the `HttpClient` owns and disposes the supplied handler.

## Builder operations

| Area | Methods |
| --- | --- |
| User agent | `AddUserAgent` |
| Default headers | `AddDefaultHeader`, `RemoveDefaultHeader`, `ClearDefaultHeaders` |
| Authentication | `AddAuthenticationHeader`, `RemoveAuthenticationHeader` |
| Timeout | `SetTimeout` |
| Handler | `AddHandler`, `ConfigureHandler` |
| Cookie container | `AddCookieContainer`, `ClearCookieContainer` |
| Individual cookies | `AddCookie`, `AddCookies`, `RemoveCookie`, `RemoveCookies`, `ClearCookies` |

## Logging

Pass any `Microsoft.Extensions.Logging.ILogger` implementation to the client:

```csharp
RestlingClient client = new(builder, logger)
{
    EnableVerboseLogging = false
};
```

`EnableVerboseLogging` controls detailed trace logging and defaults to `true`. Trace messages can include request URIs, authentication and custom header values, and serialized request payloads. Disable it when those values are sensitive, and configure production logging levels accordingly.

## Lifetime and disposal

`RestlingClient` implements `IDisposable`. Its `DisposeContext` property determines whether disposing the client also disposes its `HttpClientContext`:

```csharp
RestlingClient client = new(builder)
{
    DisposeContext = true
};
```

Choose ownership deliberately. Do not dispose a shared context while another client is still using it.

## Access the context

The built context is available through `client.ClientContext`. It exposes the underlying `HttpClient`, handler, and cookie container for scenarios not covered by the builder.
