# Integration Tests

After our good results with the Dev tests we started trying to ingest semi-real data from the Magento db (MySQL) in order to test if all the incrementing/timestamp functionalities of the connector works properly. In this description, we'll talk about the timestamp functionality in the Magento db where each entries in the tables had a field named `updated_at` filled with a timestamp that cannot be `NULL`. 

### Note
You can use your favorite database instead of PostgreSQL, but adjust the **connection.url** setting for your database. This Platform includes JDBC drivers for SQLite, PostgreSQL and MySQL, but if you're using a different database you'll also need to make sure the JDBC driver is available on the Kafka Connect process's CLASSPATH.

## What we did - Setup part
After the creation of the database we insert a table named `atlas_test` with this structure inside:
```ini
"INSERT INTO atlas_test VALUES({id},TIMESTAMP '{time}','{name}',{age},'{adress}','{salary}');"
```

Then we made a configuration JSON in order to load data from this database. This file was sended through the [Kafka Rest API](http://kafka.apache.org/documentation.html#connect_rest) and contains the following settings:

```ini
{
   "name": "kafka-connect-jdbc",
   "config": {
       "connector.class": "io.confluent.connect.jdbc.JdbcSourceConnector",
       "connection.url": "jdbc:postgresql://devatlodpdata02:5432/ATLAS_TEST?user=atlas&password=atlas",
       "mode": "incrementing",
       "tasks.max": "1",
       "incrementing.column.name": "id",
       "topic.prefix": "test-postgresql-jdbc-"
   }
}
```

The first few settings are common settings you'll specify for all connectors. The `connection.url` specifies the database to connect to, in this case a local PostreSQL database file. The mode indicates how we want to query the data. In this case, we have an auto-incrementing unique ID, so we select incrementing mode and set `incrementing.column.name`. In this mode, each query for new data will only return rows with IDs larger than the maximum ID seen in previous queries. Finally, we can control the names of the topics that each table's output is sent to with the `topic.prefix` setting. Since we only have one table, the only output topic in this example will be **test-postgresql-jdbc-atlas_test**.

After starting the Distributed version of the JDBC connector, in order to check that it has copied the data that was present when we started Kafka Connect, we also started a console consumer, reading from the beginning of the topic:

```ini
$ ./bin/kafka-avro-console-consumer --new-consumer --bootstrap-server localhost:9091 --topic test-postgresql-jdbc-atlas_test --from-beginning
```

## Offset management and fault tolerance testing
Now, keeping the consumer process running, we added thousand of records into the database. For doing that we made a python script that generate random row records into the PostreSQL db.
We generate records for hours, stopping and starting again sometimes the JDBC connector (or killing badly it shoutting down all of the other services) in order to see if the old entries were not repeated. Example on the consumer process:

```ini
{"id":3,"time":{"string":"11/30/2015  4:15:24 PM"},"name":{"string":"cathy"},"age":{"int":"25"},"adress":{"string":"adress_example"},"salary":{"int":"50000"}}
```

So with this test we ensure that the including offset management and fault tolerance, work with the JDBC connector. It is possible to restart and kill the processes and they will pick up where they left off, copying only new data (as defined by the mode setting).