The durable sink will send log events will send log events to Grafana Loki. A durable sink will persist log events on disk before sending them, thus protecting against data loss after a system or process restart.

The buffer files will use a rolling behavior defined by the time interval specified in `bufferPathFormat`, i.e. a new buffer file is created every time a new interval is started. The maximum size of a file is defined by `bufferFileSizeLimitBytes`, and when that limit is reached all incoming log events will be dropped until a new interval is started.

## Example

```csharp
ILogger log = new LoggerConfiguration()
  .WriteTo.DurableGrafanaLokiUsingTimeRolledBuffers("http://localhost:3100")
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
        "Name": "DurableGrafanaLokiUsingTimeRolledBuffers",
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

The following arguments are available when creating a durable HTTP sink using time rolled buffers.
- `uri` - The root URI of Loki.
- `bufferPathFormat` - The relative or absolute path format for a set of files that will be used to buffer events until they can be successfully sent over the network. Default value is `"Buffer-{Date}.json"`. To use file rotation that is on an 30 or 60 minute interval pass `"Buffer-{HalfHour}.json"` or `"Buffer-{Hour}.json"`.
- `bufferFileSizeLimitBytes` - The approximate maximum size, in bytes, to which a buffer file for a specific time interval will be allowed to grow. By default no limit will be applied.
- `bufferFileShared` - Allow the buffer file to be shared by multiple processes. Default value is false.
- `retainedBufferFileCountLimit` - The maximum number of buffer files that will be retained, including the current buffer file. Under normal operation only 2 files will be kept, however if the log server is unreachable, the number of files specified by `retainedBufferFileCountLimit` will be kept on the file system. For unlimited retention, pass `null`. Default value is 31.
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