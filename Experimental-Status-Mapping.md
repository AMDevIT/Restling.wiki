# Experimental status-based response mapping

> **Development status:** this API is implemented in the development branch but is not part of the current main release.
> Names, behavior, and availability may change before it is promoted to the primary release.

`RestRequest.ResponseMappings` can select the response data type from the HTTP status code without requiring a shared marker
interface:

```csharp
RestRequest request = new(uri, HttpMethod.Get);
request.ResponseMappings
       .ForStatus<SuccessModel>(HttpStatusCode.OK)
       .ForClientErrors<ProblemModel>()
       .Fallback<UnexpectedResponse>();

RestRequestResult result = await client.ExecuteRequestAsync(request);
if (result.MappedData is SuccessModel success)
{
    // Use the status-selected model.
}
```

Available registrations include exact statuses, inclusive ranges, informational/success/redirection/client-error/server-error
classes, the combined error range, and a fallback. Exact mappings win; overlapping non-exact mappings use registration order;
registering an exact status again replaces its previous mapping.

The selected value is decoded once into `MappedData`; ordinary `Data` remains unchanged. `MappedDataType` identifies the
selected type and `TryGetMappedData<T>()` provides typed access. Decode failures are exposed through `MappedDataException`
without discarding HTTP metadata, raw content, or Problem Details.

Streaming multipart responses are outside this contract because they do not produce one buffered result.
