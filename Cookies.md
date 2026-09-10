# Cookies

Restling enables cookies on its default native handler and lets you inject cookies individually, supply a
`CookieContainer`, or attach an `ICookiesStorageProvider`.

## Add individual cookies

```csharp
HttpCookieData sessionCookie = new("session-id",
                                   sessionId,
                                   domain: "api.example.com",
                                   path: "/",
                                   isSecure: true);

HttpClientContextBuilder builder = new();
builder.AddCookie(sessionCookie);
```

The builder also provides `AddCookies`, `RemoveCookie`, `RemoveCookies`, and `ClearCookies`.

## Supply a cookie container

```csharp
CookieContainer cookieContainer = new();
cookieContainer.Add(new Uri("https://api.example.com"),
                    new Cookie("session-id", sessionId));

HttpClientContextBuilder builder = new();
builder.AddCookieContainer(cookieContainer);
```

The selected native handler uses the same container. Explicit container selection takes precedence over handler setup order;
without an explicit container, an existing native handler jar is preserved.

## Attach a provider

```csharp
CookieStorageProvider storage = new();
HttpClientContextBuilder builder = new();
builder.AddCookieStorageProvider(storage);
```

The provider owns the live cookie jar used by Restling. It is loaded once before the first request and notified after HTTP
responses. Restling does not call `SaveAsync` automatically on the basic provider. For automatic or encrypted persistence,
see [Cookie persistence](Cookie-Persistence).

Opaque custom or delegating handlers are not introspected; their cookie behavior remains the caller's responsibility.
