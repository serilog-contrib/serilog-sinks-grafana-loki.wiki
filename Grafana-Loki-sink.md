The non-durable sink will send log events to Grafana Loki. A non-durable sink will lose data after a system or process restart.

## Example

```csharp
ILogger logger = new LoggerConfiguration()
    .WriteTo.GrafanaLoki("http://localhost:3100")
    .CreateLogger();

logger.Information("The god of the day is {@God}", odin)
```

Used in conjunction with [Serilog.Settings.Configuration](https://github.com/serilog/serilog-settings-configuration) the same sink can be configured in the following way:

```json
{
  "Serilog": {
    "Using": [
      "Serilog.Sinks.Grafana.Loki"
    ],
    "MinimumLevel": {
      "Default": "Debug"
    },
    "WriteTo": [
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
          "outputTemplate": "{Timestamp:dd-MM-yyyy HH:mm:ss} [{Level:u3}] [{ThreadId}] {Message}{NewLine}{Exception}"
        }
      }
    ]
  }
}
```

## Arguments

The following arguments are available when creating a HTTP sink.

- `uri` - The root URI of Loki.
- `labels` - The globals log event labels, which will be user for enriching all requests.
- `filtrationMode` - The mode for labels filtration.
- `filtrationLabels` - The list of label keys used for filtration.
- `credentials` - Authorization credentials.
- `outputTemplate` - A message template describing the format used to write to the sink. Default value is `[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}`
- `batchPostingLimit` - The maximum number of events to post in a single batch. Default value is 1000.
- `restrictedToMinimumLevel` - The minimum level for events passed through the sink.
- `queueLimit` - The maximum number of events stored in the queue in memory, waiting to be posted over the network. Default value is infinitely.
- `period` - The time to wait between checking for event batches. Default value is 2 seconds.
- `textFormatter` - The formatter rendering individual log events into text, for example JSON. Default value is `MessageTemplateTextFormatter`.
- `httpClient` - A custom `IHttpClient` implementation. Default value is `DefaultLokiHttpClient`.
