Serilog 4.x exposes `LogEvent.TraceId` and `LogEvent.SpanId`, populated from the ambient `System.Diagnostics.Activity`. When enabled, the sink writes them as top-level fields in the JSON log body.

## Enabling

```csharp
.WriteTo.GrafanaLoki(
    "http://localhost:3100",
    enrichTraceId: true,
    enrichSpanId: true)
```

```json
{
  "Name": "GrafanaLoki",
  "Args": {
    "uri": "http://localhost:3100",
    "enrichTraceId": true,
    "enrichSpanId": true
  }
}
```

Both default to `false`.

## Where the values come from

The sink does not start activities; it reads the trace context already on the `LogEvent`. That context is populated for you by `Serilog.AspNetCore` (`UseSerilog`) and `Serilog.Extensions.Logging`, which copy the current `Activity.TraceId` / `SpanId` onto each event.

Outside those integrations, an `Activity` must be active — started by ASP.NET Core, `HttpClient`, or your own `ActivitySource` — for the fields to be written. If there is no trace context on the event, the fields are simply omitted.

## Output

The values are written as lowercase hex strings:

```json
{
  "Message": "...",
  "MessageTemplate": "...",
  "TraceId": "0af7651916cd43dd8448eb211c80319c",
  "SpanId": "b7ad6b7169203331"
}
```

Because they live in the JSON body, you can surface them at query time with `| json` (see [[Using LokiJsonTextFormatter and Grafana Loki json parser]]) and wire them to a tracing backend such as Tempo using Grafana derived fields.
