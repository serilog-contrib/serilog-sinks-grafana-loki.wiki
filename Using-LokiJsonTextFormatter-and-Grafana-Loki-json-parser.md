## Prerequisites

You need _Loki_ 2.0 or higher and _Serilog.Sinks.Grafana.Loki_ v5.1.2 or higher

## What is the feature?

From [Loki 2.0](https://grafana.com/blog/2020/10/28/loki-2.0-released-transform-logs-as-youre-querying-them-and-set-up-alerts-within-loki/) you could extract labels from log lines at query time. This will help us to keep a [cardinality](https://grafana.com/blog/2020/04/21/how-labels-in-loki-can-make-log-queries-faster-and-easier/#best-practices) low and query through the logs.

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
          "textFormatter": "Serilog.Sinks.Grafana.Loki.LokiJsonTextFormatter, Serilog.Sinks.Grafana.Loki",
          "labels": [
            {
              "key": "app",
              "value": "web_app"
            }
          ],
          "filtrationMode": "Include",
          "filtrationLabels": [
            "app"
          ],
          "outputTemplate": "{Timestamp:dd-MM-yyyy HH:mm:ss} [{Level:u3}] [{ThreadId}] {Message}{NewLine}{Exception}",
          "createLevelLabel": true,
          "useInternalTimestamp": true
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

