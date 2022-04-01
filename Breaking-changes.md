## [v8](https://github.com/mishamyte/serilog-sinks-grafana-loki/releases/tag/v8.0.0-beta.0)
* `LokiJsonTextFormatter` is used as a default text formatter. Removed property `outputTemplate`
* Removed interface `ILabelAwareTextFormatter`
* Redesigned approach of mapping properties to labels: removed `filtrationMode` and `filtrationLabels`, added `propertiesAsLabels`
* Properties, mapped to the labels won't be passed to the text formatter
* Redesigned behavior of log level data (`level` label): removed `createLevelLabel`
* Added `IReservedPropertyRenamingStrategy` and `reservedPropertyRenamingStrategy` configuration property

More detailed description and reasons behind this changes are described [here](https://github.com/serilog-contrib/serilog-sinks-grafana-loki/discussions/99)

## [v7](https://github.com/mishamyte/serilog-sinks-grafana-loki/releases/tag/v7.0.0)
* Now `level` label is not created by default

To keep previous behavior set `createLevelLabel` to `true` at sink configuration

```csharp
 .WriteTo.GrafanaLoki(
                    "http://localhost:3100",
                    createLevelLabel: true)
```

```json
      {
        "Name": "GrafanaLoki",
        "Args": {
          "uri": "http://localhost:3100",
          "createLevelLabel": true
        }
      }
```

## [v6](https://github.com/mishamyte/serilog-sinks-grafana-loki/releases/tag/v6.0.0)
* Deprecated dependency `Serilog.Sinks.Http`
* Replaced `IHttpClient` with `ILokiHttpClient`
Migration guide: 
You will have to migrate your code if you've implemented your own version of `ILokiHttpClient`. The signature of method `ILokiHttpClient.PostAsync` (before upgrade `IHttpClient.PostAsync` has changed from Task<HttpResponseMessage> PostAsync(string, HttpContent) to Task<HttpResponseMessage> PostAsync(string, Stream).

Before upgrade:
```csharp
public class CustomLokiHttpClient : IHttpClient
{
  // Code removed for brevity...

  public async Task<HttpResponseMessage> PostAsync(string requestUri, HttpContent content)
  {
    // Here you probably have some code updating the content,
    // and then you send the request
    return await httpClient.PostAsync(requestUri, content)
  }
}
```

After update:
```csharp
public class CustomLokiHttpClient : ILokiHttpClient
{
  // Code removed for brevity...

  public async Task<HttpResponseMessage> PostAsync(string requestUri, Stream contentStream)
  {
      using var content = new StreamContent(contentStream);

      // Here you probably have some code updating the content,
      // and then you send the request
      return await httpClient.PostAsync(requestUri, content)
  }
}
```

## [v5](https://github.com/mishamyte/serilog-sinks-grafana-loki/releases/tag/v5.0.0)
* Removed `DurableGrafanaLokiUsingTimeRolledBuffers` and `DurableGrafanaLokiUsingFileSizeRolledBuffers`

## [v4](https://github.com/mishamyte/serilog-sinks-grafana-loki/releases/tag/v4.0.0)
* Replaced `excludedLabels` with `filtrationMode` and `filtrationLabels`