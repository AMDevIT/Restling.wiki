# Content codecs

Restling uses an immutable, first-match-wins `ContentCodecRegistry` for buffered content. Every `HttpClientContext` receives
the built-in JSON, XML, text, binary/raw, and multipart readers. Custom codecs can be prepended with `AddCodec`.

## Built-in behavior

- JSON supports System.Text.Json and Newtonsoft.Json selection.
- XML disables external entity processing by default.
- Text and binary codecs preserve the original response content.
- `MultipartContentCodec` reads buffered `multipart/*` responses.
- RFC 9457 Problem Details support is opt-in through the configured codec registry.

Request payloads keep the historical JSON behavior unless a typed `RestRequest<T>` sets `UseContentCodec = true`.

## Custom codec

```csharp
HttpClientContextBuilder builder = new();
builder.AddCodec(new CsvContentCodec());

RestlingClient client = new(builder);
RestRequestResult<List<Product>> result =
    await client.GetAsync<List<Product>>(uri, cancellationToken: cancellationToken);
```

The optional `Restling.Csv` package uses CsvHelper and supports configurable culture, delimiters, headers, maps, and
converters. CSV request bodies require `ContentMediaType = HttpMediaType.TextCsv` and `UseContentCodec = true`.

Codecs are selected by media type and target type. The registry snapshot is captured by the context, so request execution is
consistent even if application configuration changes later.
