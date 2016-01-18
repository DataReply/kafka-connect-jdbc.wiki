## Running the connector in Distributed Mode
Distributed mode provides scalability and automatic fault tolerance for Kafka Connect. In distributed mode, you start many worker process using the same `group.id` and they automatically coordinate to schedule execution of connectors and tasks across all available workers. If you add a worker, shutdown a worker, or a worker fails unexpectedly, the rest of the workers detect this and automatically coordinate to redistribute connectors and tasks across the updated set of available workers.

Interaction with a distributed-mode cluster is via the REST API. To create a connector, you start the workers and then make a REST request to create a connector. Unlike many other systems, Kafka Connect workers do not have a special "leader" process that you have to interact with to use the REST API; all nodes can respond to REST requests, including creating, listing, modifying, and destroying connectors.

In distributed mode, the workers need to be able to discover each other and have shared storage for connector configuration and offset data. In addition to the usual worker settings, you'll want to ensure you've configured the following for this cluster:
* `group.id`
* `config.storage.topic`
* `offset.storage.topic`

To start a distributed worker, run the distributed agent setting the following properties:
* **brokers** comma separated list of kafka brokers to use
* **group** group id to use
* **cluster** name to use for the Kafka-Connect cluster
* **registry** url of the schema registry
* **offsets** name of the topic on which save the offsets
* **configs** name of the topic on which save the connector configuration
* **port** port of the rest service for the worker

### Edit a Connector
To create a new connector using the given configuration you need to make a POST request on the host where the agent is running. 
To update the configuration for an existing connector you need to make a PUT request on the host where the agent is running.

**Example request:**
```HTTP
POST /connectors HTTP/1.1
Host: [host where the connector is running]
Content-Type: application/json
Accept: application/json

{
   "name": "kafka-connect-jdbc",
   "config": {
       "connector.class": "io.confluent.connect.jdbc.JdbcSourceConnector",
       "connection.url": "jdbc:mysql://localhost:port/db_name?user=user&password=password",
       "mode": "incrementing",
       "tasks.max": "1",
       "incrementing.column.name": "id",
       "topic.prefix": "test-mysql-jdbc-",
       "table.types": "TABLE,VIEWS"
   }
}
```

**Example response:**
```HTTP
POST /connectors HTTP/1.1
Host: [host where the connector is running]
Content-Type: application/json
Accept: application/json

{
   "name": "kafka-connect-jdbc",
   "config": {
       "connector.class": "io.confluent.connect.jdbc.JdbcSourceConnector",
       "connection.url": "jdbc:mysql://localhost:port/db_name?user=user&password=password",
       "mode": "incrementing",
       "tasks.max": "1",
       "incrementing.column.name": "id",
       "topic.prefix": "test-mysql-jdbc-",
       "table.types": "TABLE,VIEWS"
   },
    "tasks": [
        { "connector": "kafka-connect-jdbc", "task": 1 }
    ]
}
```

**Configuration properties:**
* **connector.class**: the Java class to use for the connector
* **connection.url**: JDBC connection URL for the database to load
* **mode**: the mode for updating a table each time it is polled (usually incrementing or timestamp)
* **incrementing.column.name**: the name of the strictly incrementing column to use to detect new rows. Any empty value indicates the column should be autodetected by looking for an auto-incrementing column. This column may not be nullable.(with incrementing mode)
* **timestamp.column.name**: the name of the timestamp column to use to detect new or modified rows. This column may not be nullable. (with timestamp mode)
* **table.whitelist**: list of tables to include in copying. If specified, table.blacklist may not be set.
* **topic.prefix**: prefix to prepend to table names to generate the name of the Kafka topic to publish data
* **tasks.max**: number of tasks (usually equal to 1)

When running, the connector will create a task and publish all the mutation messages in a Kafka Topic with the same name of the table name, prefixed by the value putted into topic.prefix property.


### Delete a Connector
**Example request:**
```HTTP
DELETE /connectors/kafka-connect-jdbc HTTP/1.1
Host: [host where the connector is running]
```

**Example response:**
```HTTP
HTTP/1.1 204 No Content
```