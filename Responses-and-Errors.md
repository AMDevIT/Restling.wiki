# Responses and errors

Every buffered operation returns `RestRequestResult` or `RestRequestResult<T>`. The result retains status code, elapsed time,
headers, redirect location, content type, charset, string content, raw bytes, decoded data, and exceptions.

## Buffered and streaming execution

Buffered send, transport, and decoding failures are represented in the result. Streaming APIs, including
`multipart/x-mixed-replace`, preserve exception propagation and release the response when enumeration ends or stops early.

The HTTP pipeline centralizes sending, timing, decoding, logging, response disposal, and request-specific transport selection.
It does not dispose a shared `HttpClientContext` unless ownership says it should.

## Successful and failed responses

Use `IsSuccessful`, `StatusCode`, `Exception`, `Content`, `RawContent`, and `Headers` together. HTTP failures retain their
metadata; a transport or decoding exception does not erase the server response. Historical serializer and null-payload
compatibility rules are preserved across convenience methods and explicit request objects.

## Problem Details

RFC 9457 JSON Problem Details can be decoded when the response content type is supported. Standard members are validated and
extension members are retained. Inspect the problem details together with the HTTP status and raw content.

## Truncated response recovery

When a request-specific direct or custom transport fails with `HttpRequestError.ResponseEnded`, Restling evicts that cached
alternative transport. The next request creates a fresh handler and connection pool. The default context transport is not
invalidated and Restling does not retry automatically.

See [Experimental status mapping](Experimental-Status-Mapping) for the development-only response mapping API.
