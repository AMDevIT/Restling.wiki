# Serialization

Restling can serialize request payloads and deserialize JSON or XML responses. JSON processing supports System.Text.Json and Newtonsoft.Json.
The extensible content-codec model, including multipart, Problem Details, and optional CSV, is documented in [Content codecs](Content-Codecs).

## Automatic JSON selection

The default value is `PayloadJsonSerializerLibrary.Automatic`. Restling inspects model metadata to select a serializer. If attributes from both libraries are detected, Newtonsoft.Json has priority.

```csharp
RestlingClient client = new();
```

## Client-wide selection

```csharp
using AMDevIT.Restling.Core.Serialization;

RestlingClient client = new()
{
    SelectedDefaultSerializationLibrary = PayloadJsonSerializerLibrary.SystemTextJson
};
```

Available values are:

- `Automatic`
- `NewtonsoftJson`
- `SystemTextJson`

## Per-request selection

Convenience methods accept an optional serializer override:

```csharp
RestRequestResult<Customer> result = await client.GetAsync<Customer>(uri,
                                                                     forcePayloadJsonSerializerLibrary: PayloadJsonSerializerLibrary.NewtonsoftJson,
                                                                     cancellationToken: cancellationToken);
```

Advanced request objects expose `ForcePayloadJsonSerializerLibrary`:

```csharp
RestRequest request = new(uri, AMDevIT.Restling.Core.HttpMethod.Get)
{
    ForcePayloadJsonSerializerLibrary = PayloadJsonSerializerLibrary.SystemTextJson
};
```

## Content types

Restling uses the response `Content-Type` to choose the appropriate decoder. `HttpMediaType` provides constants such as:

- `HttpMediaType.ApplicationJson`
- `HttpMediaType.ApplicationXml`
- `HttpMediaType.ApplicationOctetStream`
- `HttpMediaType.ApplicationFormUrlEncoded`
- `HttpMediaType.TextPlain`

Set `RestRequest<T>.ContentMediaType` or `RestRawRequest.ContentType` when the request body needs an explicit type.

## XML safety

External entity processing is disabled by default during XML deserialization. This prevents XML External Entity (XXE) payloads from resolving external resources. See [Security](Security) before changing XML or URI safety behavior.

## Binary content

Use `GetAsync<byte[]>` for binary resources. The typed `Data` property contains the bytes, while `RawContent` remains available on every result.
