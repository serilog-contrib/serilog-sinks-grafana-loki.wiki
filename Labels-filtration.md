## What is a label?

According to [Grafana Loki documentation](https://grafana.com/blog/2020/04/21/how-labels-in-loki-can-make-log-queries-faster-and-easier): 

_Labels are key value pairs and can be defined as anything! We like to refer to them as metadata to describe a log stream._
_Labels in Loki perform a very important task: They define a stream. More specifically, the combination of every label key and value defines the stream. If just one label value changes, this creates a new stream._

## Why do we need filtration?

Every unique combination of labels creates a new separate stream in Loki. Big count of streams can kill Loki and called high cardinality.
In case of structured logging every log event property translates into label, which cause a lot of metadata for a simple log entry.
For example, next labels are created for a standard ASP.NET Core Web API call: ActionId, ActionName, ConnectionId, Message, MessageTemplate, RequestId, RequestPath, SourceContext, Timestamp, Level. This is a lot of labels with a dynamic values.
For this situation Serilog.Sinks.Grafana.Loki provides a mechanism, called label filtration.
Label filtration is a way to specify explicitly what log properties are important for the indexing. 

## Filtration modes
There are two modes for label filtration:
* Include - the sink converts only allowed properties to labels
* Exclude - the sink excludes defined properties from labels

Both modes require a filtrationLabels list to work.

Also, there are some additional rules:
* Global labels always included, cause the are defined explicitly
* Level label is defining label for log level, so it has own configuration property - `createLevelLabel`

## JSON configuration example
```json
    "filtrationMode": "Include",
    "filtrationLabels": [
         "ActionName"
     ],
```