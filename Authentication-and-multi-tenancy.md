## Basic authentication

```csharp
.WriteTo.GrafanaLoki(
    "http://localhost:3100",
    credentials: new LokiCredentials { Login = "user", Password = "pass" })
```

```json
{
  "Name": "GrafanaLoki",
  "Args": {
    "uri": "http://localhost:3100",
    "credentials": { "login": "user", "password": "pass" }
  }
}
```

The sink sends these as an HTTP `Basic` `Authorization` header.

> Basic auth is applied only to a client the sink creates (the default, or when you pass `httpMessageHandler`). If you inject your own `httpClient`, the sink does not touch its headers — set `Authorization` on that client yourself.

## Multi-tenancy

Set `tenant` to send Loki's `X-Scope-OrgID` header:

```csharp
.WriteTo.GrafanaLoki("http://localhost:3100", tenant: "tenant-1")
```

```json
{
  "Name": "GrafanaLoki",
  "Args": {
    "uri": "http://localhost:3100",
    "tenant": "tenant-1"
  }
}
```

Like basic auth, the tenant header is only added to a client the sink owns; with an injected `httpClient`, add `X-Scope-OrgID` yourself. If the value cannot be set as a header (invalid characters), the sink logs a warning to `SelfLog` and continues without it.

## Bearer tokens / OAuth2

There is no dedicated option. Attach the token through the injected client — either a default `Authorization` header on an `HttpClient`, or a `DelegatingHandler` that refreshes the token per request. See [[Custom HttpClient]].
