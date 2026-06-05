## Prerequisites

You need _Loki_ 2.0 or higher and _Serilog.Sinks.Grafana.Loki_ v5.1.2 or higher

## What is the feature?

From [Loki 2.0](https://grafana.com/blog/2020/10/28/loki-2.0-released-transform-logs-as-youre-querying-them-and-set-up-alerts-within-loki/) you could extract labels from log lines at query time. This will help us to keep a [cardinality](https://grafana.com/blog/2020/04/21/how-labels-in-loki-can-make-log-queries-faster-and-easier/#best-practices) low and query through the logs.

From _Serilog.Sinks.Grafana.Loki_ v8.0.0 `LokiJsonTextFormatter` is used as a default formatter in the sink.

> **V9 notes:** each JSON line contains `Message`, `MessageTemplate`, every event property, an optional `Exception` object (see [[Custom exception formatting]]) and — when enabled — `TraceId` / `SpanId` (see [[Trace and span enrichment]]). Property names that collide with these reserved keys are prefixed with `_` (e.g. a property named `Message` is emitted as `_Message`).

## How it works?

`Serilog.Sinks.Grafana.Loki.SampleWebApp` is used in the next example. 

For example, we have a standard web application with a next configuration:
```json
{
  "Serilog": {
    "Using": [
      "Serilog.Sinks.Console",
      "Serilog.Sinks.Grafana.Loki"
    ],
    "MinimumLevel": {
      "Default": "Debug",
      "Override": {
        "Microsoft": "Warning",
        "System": "Warning"
      }
    },
    "Enrich": [
      "WithThreadId"
    ],
    "WriteTo": [
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "{Timestamp:dd-MM-yyyy HH:mm:ss} [{Level:u3}] [{ThreadId}] {Message}{NewLine}{Exception}"
        }
      },
      {
        "Name": "GrafanaLoki",
        "Args": {
          "uri": "http://localhost:3100",
          "labels": [
            {
              "key": "app",
              "value": "web_app"
            }
          ],
          "propertiesAsLabels": [
            "app"
          ]
        }
      }
    ]
  }
}
```

Simple logging method is
```csharp
        [HttpGet("info")]
        public IActionResult GetInfo()
        {
            var odin = new {Id = 1, Name = "Odin"};
            _logger.LogInformation("God of the day {@God}", odin);
            return Ok(odin);
        }
```

In this case, using next filter
```codeql
{app="web_app"}
``` 
we could see
![1](https://user-images.githubusercontent.com/5649656/140620823-0deaac1f-5e9f-4a27-a12a-5e2bf9d5bba4.PNG)

In this case you see metadata as a detected fields. This is cool, but not useful for querying. 

So the next step is to add a `json` parser, which will turn our detected fields into _query time labels._

```codeql
{app="web_app"} | json
```
Our message will be destructured into:
![2](https://user-images.githubusercontent.com/5649656/140620957-2d540d70-8a94-4496-b072-e10cb20afaa2.PNG)

And the next step will be adding the filter:
```codeql
{app="web_app"} | json | ConnectionId="0HMD1AQG310G0"
```

And your result will be filtered by criteria.

