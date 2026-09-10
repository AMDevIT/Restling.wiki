# Proxy routing

## Context-wide proxy

```csharp
HttpClientContextBuilder builder = new();
builder.AddProxy("http://proxy.example.com:8080", allowAutoRedirect: false);
```

`AddProxy` supports absolute `http`, `https`, `socks4`, `socks4a`, and `socks5` URIs. Credentials, paths, queries, and
fragments in the proxy URI are rejected. Configure proxy credentials through the native handler's `Proxy.Credentials`.
The boolean controls automatic HTTP redirects, not proxy bypass.

Directly supplied `SocketsHttpHandler` and `HttpClientHandler` instances are configured without replacing their cookies or
ownership. Opaque custom/delegating handlers are rejected because their transport cannot be safely inspected.

## Per-request routing

```csharp
RestRequest request = new(uri, HttpMethod.Get)
{
    ProxyOptions = RequestProxyOptions.Custom("http://other-proxy.example.com:8080",
                                              allowAutoRedirect: true)
};

RestRequestResult result = await client.ExecuteRequestAsync(request);
```

Use `RequestProxyOptions.Default` for the context transport, `Direct()` to bypass explicit and system proxies, or `Custom()`
for a dedicated proxy. The option applies to typed, raw, form, multipart, and mixed-replace streaming requests, and direct
GET/POST/PUT/DELETE overloads expose equivalent parameters.

Equivalent proxy and redirect selections reuse one alternative connection pool. Different selections stay isolated. Alternative
transports share the context cookie container, copy the default client's settings, and are disposed with the context.

The default builder creates native alternative handlers. If a handler was supplied or customized, register
`AddRequestHandlerFactory(cookieContainer => ...)`; Restling cannot safely clone arbitrary TLS, certificate, pooling, or
delegating-handler settings. Without a factory, default routing still works but `Direct` and `Custom` fail explicitly.

If an alternative transport reports `HttpRequestError.ResponseEnded`, Restling evicts it. It does not retry automatically.
