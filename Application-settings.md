The process of releasing software often starts with deployment to a staging environment, and after quality is assured the software is promoted to production. To minimize the risk of introducing new bugs one would like to promote the same binary, but with changes to the configuration. This means that configuration cannot be defined at compile-time, it must be applied at run-time. This is where the story of application settings begin.

The initiative from Microsoft to introduce [Microsoft.Extensions.Configuration](https://www.nuget.org/packages/Microsoft.Extensions.Configuration/) meant that other libraries, like Serilog, had a solid foundation to build their own configuration upon. This sink, in combination with [Serilog.Settings.Configuration](https://github.com/serilog/serilog-settings-configuration), supports application configuration by using [Microsoft.Extensions.Configuration.Json](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Json/) or any other provider. The limited type system in JSON however forces us to write some of the configuration parameters in a slightly different way. The following chapters will list all configurable parameters and highlights those that in JSON have a different format than those defined in code.

## Grafana Loki sink

| Parameter name             | CLR type                | JSON type          | JSON remarks | JSON example |
| -------------------------- | ------------------------ | -------------------| ------------ | ------------ |
| `uri`                      | `string`                 | `string`           |              |              |
| `labels`                   | `IEnumerable<LokiLabel>` | `array of objects` |              |              |
| `filtrationMode`           | `LokiLabelFiltrationMode`| `string          ` | See [Enum.Parse](https://docs.microsoft.com/dotnet/api/system.enum.parse?view=netstandard-2.0#System_Enum_Parse_System_Type_System_String_)              | "Include"             |
| `filtrationLabels`         | `IEnumerable<string>`    | `array of strings` |              |              |
| `credentials`              | `LokiCredentials`        | `object`           |              |              |
| `outputTemplate`           | `string`                 | `string`           |              |              |
| `restrictedToMinimumLevel` | `LogEventLevel`          | `string`           | See [Enum.Parse](https://docs.microsoft.com/dotnet/api/system.enum.parse?view=netstandard-2.0#System_Enum_Parse_System_Type_System_String_) | `"Verbose"` |
| `batchPostingLimit`        | `int`                    | `integer`          |              |              |
| `queueLimit`               | `int`                    | `integer`          |              |              |
| `period`                   | `TimeSpan`               | `string`           | See [TimeSpan.Parse](https://docs.microsoft.com/dotnet/api/system.timespan.parse?view=netstandard-2.0#System_TimeSpan_Parse_System_String_) | `"00:00:02"` |
| `textFormatter`            | `ITextFormatter`         | `string`           | See [Type.GetType](https://docs.microsoft.com/dotnet/api/system.type.gettype?view=netstandard-2.0#System_Type_GetType_System_String_) | `"MyNamespace.MyClass, MyAssembly"` |
| `httpClient`               | `IHttpClient`            | `string`           | See [Type.GetType](https://docs.microsoft.com/dotnet/api/system.type.gettype?view=netstandard-2.0#System_Type_GetType_System_String_) | `"MyNamespace.MyClass, MyAssembly"` |

## Durable file size rolled Grafana Loki sink

| Parameter name                 | CLR type                | JSON type          | JSON remarks | JSON example |
| ------------------------------ | ----------------------- | -------------------| ------------ | ------------ |
| `uri`                          | `string`                | `string`           |              |              |
| `bufferBaseFileName`           | `string`                | `string`           |              |              |
| `bufferFileSizeLimitBytes`     | `long`                  | `integer`          |              |              |
| `retainedBufferFileCountLimit` | `int`                   | `integer`          |              |              |
| `labels`                       | `IEnumerable<LokiLabel>`| `array of objects` |              |              |
| `filtrationMode`           | `LokiLabelFiltrationMode`| `string          ` | See [Enum.Parse](https://docs.microsoft.com/dotnet/api/system.enum.parse?view=netstandard-2.0#System_Enum_Parse_System_Type_System_String_)              | "Include"             |
| `filtrationLabels`         | `IEnumerable<string>`    | `array of strings` |              |              |
| `credentials`                  | `LokiCredentials`       | `object`           |              |              |
| `outputTemplate`               | `string`                | `string`           |              |              |
| `restrictedToMinimumLevel`     | `LogEventLevel`         | `string`           | See [Enum.Parse](https://docs.microsoft.com/dotnet/api/system.enum.parse?view=netstandard-2.0#System_Enum_Parse_System_Type_System_String_) | `"Verbose"` |
| `batchPostingLimit`            | `int`                   | `integer`          |              |              |
| `queueLimit`                   | `int`                   | `integer`          |              |              |
| `period`                       | `TimeSpan`              | `string`           | See [TimeSpan.Parse](https://docs.microsoft.com/dotnet/api/system.timespan.parse?view=netstandard-2.0#System_TimeSpan_Parse_System_String_) | `"00:00:02"` |
| `textFormatter`                | `ITextFormatter`        | `string`           | See [Type.GetType](https://docs.microsoft.com/dotnet/api/system.type.gettype?view=netstandard-2.0#System_Type_GetType_System_String_) | `"MyNamespace.MyClass, MyAssembly"` |
| `httpClient`                   | `IHttpClient`           | `string`           | See [Type.GetType](https://docs.microsoft.com/dotnet/api/system.type.gettype?view=netstandard-2.0#System_Type_GetType_System_String_) | `"MyNamespace.MyClass, MyAssembly"` |

## Durable time rolled Grafana Loki sink

| Parameter name                 | CLR type                | JSON type          | JSON remarks | JSON example |
| ------------------------------ | ----------------------- | -------------------| ------------ | ------------ |
| `uri`                          | `string`                | `string`           |              |              |
| `bufferPathFormat`             | `string`                | `string`           |              |              |
| `bufferFileSizeLimitBytes`     | `long`                  | `integer`          |              |              |
| `retainedBufferFileCountLimit` | `int`                   | `integer`          |              |              |
| `labels`                       | `IEnumerable<LokiLabel>`| `array of objects` |              |              |
| `filtrationMode`           | `LokiLabelFiltrationMode`| `string          ` | See [Enum.Parse](https://docs.microsoft.com/dotnet/api/system.enum.parse?view=netstandard-2.0#System_Enum_Parse_System_Type_System_String_)              | "Include"             |
| `filtrationLabels`         | `IEnumerable<string>`    | `array of strings` |              |              |
| `credentials`                  | `LokiCredentials`       | `object`           |              |              |
| `outputTemplate`               | `string`                | `string`           |              |              |
| `restrictedToMinimumLevel`     | `LogEventLevel`         | `string`           | See [Enum.Parse](https://docs.microsoft.com/dotnet/api/system.enum.parse?view=netstandard-2.0#System_Enum_Parse_System_Type_System_String_) | `"Verbose"` |
| `batchPostingLimit`            | `int`                   | `integer`          |              |              |
| `queueLimit`                   | `int`                   | `integer`          |              |              |
| `period`                       | `TimeSpan`              | `string`           | See [TimeSpan.Parse](https://docs.microsoft.com/dotnet/api/system.timespan.parse?view=netstandard-2.0#System_TimeSpan_Parse_System_String_) | `"00:00:02"` |
| `textFormatter`                | `ITextFormatter`        | `string`           | See [Type.GetType](https://docs.microsoft.com/dotnet/api/system.type.gettype?view=netstandard-2.0#System_Type_GetType_System_String_) | `"MyNamespace.MyClass, MyAssembly"` |
| `httpClient`                   | `IHttpClient`           | `string`           | See [Type.GetType](https://docs.microsoft.com/dotnet/api/system.type.gettype?view=netstandard-2.0#System_Type_GetType_System_String_) | `"MyNamespace.MyClass, MyAssembly"` |