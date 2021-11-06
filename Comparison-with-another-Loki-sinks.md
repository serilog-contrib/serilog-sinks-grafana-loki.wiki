This is not the only one sink for Grafana Loki. 

You could find the feature comparison below.

| Feature | [Serilog.Sinks.Grafana.Loki 7.1.0](https://www.nuget.org/packages/Serilog.Sinks.Grafana.Loki) | [Serilog.Sinks.Loki 4.0.0](https://www.nuget.org/packages/Serilog.Sinks.Loki/) | [Adeptik.Serilog.Sinks.Loki 1.0.0](https://www.nuget.org/packages/Adeptik.Serilog.Sinks.Loki/) | [Serilog.Sinks.Loki.gRPC 1.0.15](https://www.nuget.org/packages/Serilog.Sinks.Loki.gRPC/) | [Serilog.Sinks.GrafanaLoki 1.0.2](https://www.nuget.org/packages/Serilog.Sinks.GrafanaLoki/) |
| ------- | ------- | ------- | ------- | ------- | ------- |
| Actual Loki API                   | + |   |   | + | + |
| Contextual labels                 | + | + |   | + | + |
| JSON configuration                | + | + | + |   | + |
| Mapping to Loki levels            | + | + |   |   |   |
| Using System.Text.Json            | + |   |   |   |   |
| Label filtration modes            | + |   |   |   |   |
| Using gzip compression            | + |   |   |   |   |
| Delivering json logs              | + |   |   |   |   |
| No dependencies on another sinks  | + |   |   |   |   |
| Using sink's internal timestamps  | + |   |   |   |   |
| Dropping rejected by Loki entries | + |   |   |   |   |