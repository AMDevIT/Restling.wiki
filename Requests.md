# Requests

`RestlingClient` provides convenience methods for common REST operations and execution methods for advanced request objects.

All direct GET, POST, PUT, and DELETE variants support typed or untyped responses, request headers, serializer selection, and
optional [per-request proxy routing](Proxy-Routing). `CancellationToken` is the final argument in proxy-enabled overloads.

## GET

Return response metadata and content without deserializing a model:

```csharp
RestRequestResult result = await client.GetAsync(uri, cancellationToken);
```

Deserialize the response into a model:

```csharp
RestRequestResult<Customer> result = await client.GetAsync<Customer>(uri,
                                                                     cancellationToken: cancellationToken);
```

## POST and PUT

Send a request model without requiring a typed response:

```csharp
RestRequestResult result = await client.PostAsync(uri,
                                                  requestData,
                                                  cancellationToken: cancellationToken);
```

Send one model and deserialize another:

```csharp
RestRequestResult<Customer> result = await client.PostAsync<Customer, CreateCustomerRequest>(uri,
                                                                                             requestData,
                                                                                             cancellationToken: cancellationToken);

RestRequestResult<Customer> updated = await client.PutAsync<Customer, UpdateCustomerRequest>(uri,
                                                                                             updateData,
                                                                                             cancellationToken: cancellationToken);
```

## DELETE

```csharp
RestRequestResult result = await client.DeleteAsync(uri, cancellationToken);

RestRequestResult<DeleteReceipt> typedResult = await client.DeleteAsync<DeleteReceipt>(uri,
                                                                                       cancellationToken: cancellationToken);
```

All GET, POST, PUT, and DELETE operations also have overloads that accept `RequestHeaders`.

## Generic request objects

Use `RestRequest` to select the HTTP method at runtime or to send a custom method:

```csharp
RestRequest request = new(uri, AMDevIT.Restling.Core.HttpMethod.Get);

RestRequestResult<Customer> result = await client.ExecuteRequestAsync<Customer>(request,
                                                                                cancellationToken: cancellationToken);
```

To send a custom verb, select `HttpMethod.Custom` and provide the verb name:

```csharp
RestRequest request = new(uri,
                          AMDevIT.Restling.Core.HttpMethod.Custom,
                          customMethod: "PATCH");
```

For a typed payload, use `RestRequest<TRequest>`:

```csharp
RestRequest<UpdateCustomerRequest> request = new(uri,
                                                 AMDevIT.Restling.Core.HttpMethod.Put,
                                                 requestData);

RestRequestResult<Customer> result = await client.ExecuteRequestAsync<Customer, UpdateCustomerRequest>(request,
                                                                                                       cancellationToken: cancellationToken);
```

Set `ContentMediaType` when the server requires a specific payload content type.

## Raw requests

Use `RestRawRequest` when the body is already serialized or must be sent verbatim:

```csharp
using AMDevIT.Restling.Core.Network;

RestRawRequest request = new(uri,
                             AMDevIT.Restling.Core.HttpMethod.Post,
                             content: json,
                             contentType: HttpMediaType.ApplicationJson)
{
    AcceptType = HttpMediaType.ApplicationJson
};

RestRequestResult<ApiResponse> result = await client.ExecuteRawRequestAsync<ApiResponse>(request,
                                                                                         cancellationToken: cancellationToken);
```

## Form URL-encoded requests

```csharp
IDictionary<string, string> fields = new Dictionary<string, string>
{
    ["grant_type"] = "client_credentials",
    ["scope"] = "api.read"
};

FormUrlEncodedRequest request = new(uri,
                                    AMDevIT.Restling.Core.HttpMethod.Post,
                                    fields);

RestRequestResult<TokenResponse> result = await client.ExecuteFormUrlEncodedRequest<TokenResponse>(request,
                                                                                                   cancellationToken: cancellationToken);
```

## Binary responses

Request a byte array to download binary content:

```csharp
RestRequestResult<byte[]> result = await client.GetAsync<byte[]>(downloadUri,
                                                                 cancellationToken: cancellationToken);

if (result.IsSuccessful && result.Data is not null)
{
    await File.WriteAllBytesAsync(destinationPath, result.Data, cancellationToken);
}
```

See [Serialization](Serialization) for payload selection and [Headers and Authentication](Headers-and-Authentication) for request-specific headers.

## Multipart requests

Use `MultipartRequest` for text, object, stream, and arbitrary content parts. See [Multipart](Multipart) for reusable request
content, buffered multipart responses, nested entities, and mixed-replace streaming.
