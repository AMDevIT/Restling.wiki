# Cookies

Restling enables cookies on its default handler and lets you inject cookies individually, supply a `CookieContainer`, or persist cookies in a file.

## Add individual cookies

```csharp
using AMDevIT.Restling.Core.Cookies;
using AMDevIT.Restling.Core.Network.Builders;

HttpCookieData sessionCookie = new("session-id",
                                   sessionId,
                                   domain: "api.example.com",
                                   path: "/",
                                   isSecure: true);

HttpClientContextBuilder builder = new();
builder.AddCookie(sessionCookie);

RestlingClient client = new(builder);
```

You can call `AddCookies` for a collection. The builder also provides `RemoveCookie`, `RemoveCookies`, and `ClearCookies`.

## Supply a CookieContainer

```csharp
using System.Net;

CookieContainer cookieContainer = new();
cookieContainer.Add(new Uri("https://api.example.com"),
                    new Cookie("session-id", sessionId));

HttpClientContextBuilder builder = new();
builder.AddCookieContainer(cookieContainer);
```

The container is assigned to a `SocketsHttpHandler` or `HttpClientHandler` when the selected handler supports cookies.

## Persist cookies

`CookieStorageProvider` stores Restling cookie data as JSON:

```csharp
using AMDevIT.Restling.Core.Cookies;
using AMDevIT.Restling.Core.Cookies.Storage;

CookieStorageProvider storage = new(cookieFilePath, logger);

await storage.AddCookieAsync(sessionCookie, cancellationToken);
await storage.SaveAsync(cancellationToken);
```

Load a previously saved file and build a container:

```csharp
CookieStorageProvider storage = new(cookieFilePath, logger);

await storage.LoadAsync(cancellationToken);
CookieContainer cookieContainer = storage.BuildCookieContainer();

HttpClientContextBuilder builder = new();
builder.AddCookieContainer(cookieContainer);
```

`LoadAsync` throws `FileNotFoundException` when the configured file does not exist. Check for the file or handle the exception during first-run initialization.

## Encrypt persisted cookies

Implement `ICookieStorageProviderEncrypter` and pass it to the provider:

```csharp
CookieStorageProvider storage = new(cookieFilePath, logger, encrypter)
{
    Encrypted = true
};
```

When `Encrypted` is true, an encrypter is required for both `LoadAsync` and `SaveAsync`. Restling does not prescribe a key-storage mechanism; use the platform's secure storage and protect keys independently from the cookie file.
