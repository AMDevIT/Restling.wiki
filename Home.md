# Restling documentation

Restling is a lightweight and configurable REST client for .NET 8, .NET 9, and .NET 10. It supports .NET applications,
including .NET for Android, .NET for iOS, and .NET MAUI.

Use this wiki to install and configure Restling, send typed and untyped requests, select serializers and content codecs,
manage cookies, route requests through proxies, compose multipart messages, and handle responses safely.

## Start here

1. [Install Restling](Installation).
2. Follow the [Quick Start](Quick-Start).
3. Review [Requests](Requests) and [Responses and Errors](Responses-and-Errors).
4. Add shared settings with [Client Configuration](Client-Configuration).

## Guides

- [Installation](Installation)
- [Quick Start](Quick-Start)
- [Requests](Requests)
- [Client Configuration](Client-Configuration)
- [Headers and Authentication](Headers-and-Authentication)
- [Serialization](Serialization)
- [Content codecs](Content-Codecs)
- [Cookies](Cookies)
- [Cookie persistence](Cookie-Persistence)
- [Multipart](Multipart)
- [Proxy routing](Proxy-Routing)
- [Ownership and disposal](Ownership-and-Disposal)
- [Responses and Errors](Responses-and-Errors)
- [Experimental status mapping](Experimental-Status-Mapping)
- [Security](Security)

## API map

| Area | Main types |
| --- | --- |
| Client | `RestlingClient`, `IRestlingClient` |
| Requests | `RestRequest`, `RestRequest<T>`, `RestRawRequest`, `FormUrlEncodedRequest` |
| Responses | `RestRequestResult`, `RestRequestResult<T>`, `ResponseHeaders` |
| Configuration | `HttpClientContextBuilder`, `HttpClientContext` |
| Headers | `RequestHeaders`, `AuthenticationHeader`, `BasicAuthenticationBuilder` |
| Serialization | `PayloadJsonSerializerLibrary`, `IContentCodec`, `ContentCodecRegistry` |
| Cookies | `HttpCookieData`, `ICookiesStorageProvider`, `CookieStorageProvider` |
| Storage packages | `JsonCookieStorageProvider`, `SqliteCookieStorageProvider` |
| Multipart | `MultipartRequest`, `MultipartDocument`, `MultipartPart` |
| Routing | `RequestProxyOptions`, `RequestProxyMode` |

The source repository and issue tracker are available at [AMDevIT/Restling](https://github.com/AMDevIT/Restling).
