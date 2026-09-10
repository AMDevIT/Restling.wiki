# Multipart

`MultipartRequest` supports `multipart/form-data` by default and any other MIME multipart subtype. Each execution creates
fresh content, so requests can be reused safely when stream and content factories are used.

```csharp
MultipartRequest request = new(uri, HttpMethod.Post);
request.AddText("description", "Quarterly report")
       .AddObject("metadata", metadata, HttpMediaType.ApplicationJson)
       .AddStream("document", () => File.OpenRead(path), "report.pdf", HttpMediaType.ApplicationPdf);

RestRequestResult<UploadResult> result =
    await client.ExecuteMultipartRequestAsync<UploadResult>(request);
```

Object parts use the context codec registry. Buffered `multipart/*` responses decode to `MultipartDocument`; parts preserve
order, duplicates, headers, raw bytes, nested entities, and the preamble/epilogue. `MultipartPart.Deserialize<T>()` uses the
originating codec registry. `multipart/related` exposes `RootPart`, and `multipart/byteranges` exposes `ContentRange`.

Signed and encrypted multipart entities are parsed structurally but are not verified or decrypted. File names are treated as
untrusted metadata and are never interpreted as local paths.

`multipart/x-mixed-replace` uses the dedicated `StreamMultipartMixedReplaceAsync` incremental
`IAsyncEnumerable<MultipartPart>` API with response-header streaming.
Parser limits cover part count, header bytes, nesting depth, and bytes per part.
