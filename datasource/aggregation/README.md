# Event Batching for IoT Analytics

This example demonstrates a common use case in IoT systems: batching events for analytics processing using Apache Camel's aggregation pattern with persistent storage.

## Use Case

In IoT environments, devices often send events at irregular intervals. Processing each event individually can be inefficient and costly. This pattern aggregates events into batches based on:

- **Count**: Complete the batch when 5 events are received
- **Timeout**: Complete the batch when no new event has arrived for 5000ms (5 seconds), even if fewer events were received

This ensures timely processing while optimizing for batch operations, which is essential for:
- Reducing database write operations
- Minimizing API calls to analytics platforms
- Optimizing network bandwidth
- Enabling efficient batch analytics processing

## How It Works

Events are aggregated by their `eventId` header using a custom aggregation strategy (`MyAggregationStrategy`) that collects event bodies into a list. The aggregation state is persisted in PostgreSQL using a JDBC aggregation repository, ensuring durability across restarts.

### Aggregation Strategy

The `MyAggregationStrategy` (event-batching.camel.yaml:20, MyAggregationStrategy.java:12) collects exchange bodies into an `ArrayList`. Each incoming event's body is appended to the list and returned as the aggregated result.

### Completion Criteria

The aggregation completes when either condition is met:
- **Completion Size**: 5 events have been collected, OR
- **Completion Timeout**: no new event has arrived for the batch for 5000ms (5 seconds)

The completion timeout counts inactivity, not the time since the first event: every new event for the same `eventId` restarts it. At startup the runtime logs `Using CompletionTimeout to trigger after 5000 millis of inactivity.`

## Running the Example

### Prerequisites

1. **Install the Forage plugin**:
   ```bash
   camel plugin add forage --gav=io.kaoto.forage:camel-jbang-plugin-forage:1.6.3
   ```

2. **Start PostgreSQL**
   ```bash
   camel infra run postgres
   ```

3. **Create the aggregation tables**
   ```bash
   ./setup-db.sh
   ```
   `setup-db.sh` runs the PostgreSQL client `psql` on the host. If you don't have it, open `psql` in the container that `camel infra run postgres` started (it's named `camel-postgres`) and paste the SQL statements from `setup-db.sh`:
   ```bash
   docker exec -it camel-postgres psql -U test -d postgres
   ```

### Run the Integration

```bash
camel run event-batching.camel.yaml application.properties org/forage/MyAggregationStrategy.java
```

The forage plugin auto-discovers the required dependencies from the properties files, so no `--dep` flags are needed.

### Send Test Events

Send events to the `direct:events` endpoint using `camel cmd send`. Events with the same `eventId` will be batched together.

```bash
# Send 3 events with eventId=1 (batch completes 5s after the last one)
camel cmd send --body="Event 1" --header="eventId=1" --endpoint="direct:events" event-batching
camel cmd send --body="Event 2" --header="eventId=1" --endpoint="direct:events" event-batching
camel cmd send --body="Event 3" --header="eventId=1" --endpoint="direct:events" event-batching

# Send 5 events with eventId=2 (batch completes immediately by size)
for i in 1 2 3 4 5; do
  camel cmd send --body="Batch $i" --header="eventId=2" --endpoint="direct:events" event-batching
done
```

## Example Output

The logs demonstrate the batching behavior:

```
2026-12-01 13:34:51.963  INFO event-batching.camel.yaml:9  : Received event with id :1 and body: Event 1
2026-12-01 13:34:54.033  INFO event-batching.camel.yaml:9  : Received event with id :1 and body: Event 2
2026-12-01 13:34:56.070  INFO event-batching.camel.yaml:9  : Received event with id :1 and body: Event 3
2026-12-01 13:34:58.109  INFO event-batching.camel.yaml:9  : Received event with id :2 and body: Batch 1
2026-12-01 13:35:00.149  INFO event-batching.camel.yaml:9  : Received event with id :2 and body: Batch 2
2026-12-01 13:35:01.908  INFO event-batching.camel.yaml:15 : Batch complete with 3 event id: 1 and events: [Event 1, Event 2, Event 3]
2026-12-01 13:35:02.178  INFO event-batching.camel.yaml:9  : Received event with id :2 and body: Batch 3
2026-12-01 13:35:04.214  INFO event-batching.camel.yaml:9  : Received event with id :2 and body: Batch 4
2026-12-01 13:35:06.257  INFO event-batching.camel.yaml:9  : Received event with id :2 and body: Batch 5
2026-12-01 13:35:06.272  INFO event-batching.camel.yaml:15 : Batch complete with 5 event id: 2 and events: [Batch 1, Batch 2, Batch 3, Batch 4, Batch 5]
```

In this example:
- **Event ID 1**: Received 3 events, batch completed by the timeout about 5 seconds after its last event (13:34:56 → 13:35:01), while events for ID 2 were still arriving
- **Event ID 2**: Received 5 events, batch completed immediately upon reaching completion size
- Events are grouped by `eventId` and processed independently

## Configuration

The `application.properties` file configures the PostgreSQL connection and aggregation repository:

```properties
forage.jdbc.db.kind=postgresql
forage.jdbc.url=jdbc:postgresql://localhost:5432/postgres

forage.jdbc.aggregation.repository.enabled=true
forage.jdbc.aggregation.repository.name=event_aggregation

forage.jdbc.transaction.enabled=true
```

The aggregation repository reference `#event_aggregation` in the YAML route (event-batching.camel.yaml:19) maps to this configuration.
