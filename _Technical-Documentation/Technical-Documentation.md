## How the connector works
The JDBC connector allows you to import data from any relational database with a JDBC driver into Kafka topics. By using JDBC, this connector can support a wide variety of databases without requiring custom code for each one.

Data is loaded by periodically executing a SQL query and creating an output record for each row in the result set. By default, all tables in a database are copied, each to its own output topic. The database is monitored for new or deleted tables and adapts automatically. When copying data from a table, the connector can load only new or modified rows by specifying which columns should be used to detect new or modified data.


## Building
This section outlines the build process of the connector.

### Requirements
* Maven3

The connector is a Java program and it's built with Maven using the standard lifecycle phases.


### Build
To build the project, change directory to the root directory of the connector and:
* mvn clean
* mvn package

After the build, in the folder ```target``` you will find the generated jar:
* kafka-connect-jdbc-1.0.jar
* kafka-connect-jdbc-1.0-with-dependencies.jar

The generated jar should be added to the java classpath in order to be used as a connector.

## Paths
Distributed default values:

```ini
port: 8084
brokers: "devatlodpbroker01:9091"
registry: "http://devatlodpbroker01:8081"
offsets: "connect-dist-offsets"
configs: "connect-dist-configs"
install_dir: "/opt/kafka-connect"
group: "connect-group"
log_dir: "/var/log/kafka-connectd"
heap_opts: "-Xmx256M"
user: "kafka"
java_home: "/usr/local/java8/"
```

JDBC agent default values:

```ini
agent_dir: "{{ install_dir }}/{{ name }}"
config dir: "{{ agent_dir }}/config"
log4j.properties: "{{ agent_dir }}/config/connect-log4j.properties"
```

## Important class and functions

### Class JdbcSourceConnector
The class inherits from `SourceConnector` and it's job is to start the connector Tasks using the supplied properties.

The `start(Map<String, String> properties)` is called for starting the connector. It checks that all the mandatory properties are configured and parses them.

It is then called the method `taskConfigs(int maxTasks)` which job is to return a set of configurations for every Task, producing as many configurations as the number putted on the jdbc configuration.

### Class JdbcSourceTask
The class implements the `SourceTask` class and it's the responsible for publishing data to Kafka.

The `start(Map<String, String> properties)` is responsible for creating the Schema to use for validating data, it loads the saved offsets and it initializes and starts a `JdbcConnector`.

Inside the `poll()` method the `TableQuerier` is asked for new rows to publish on Kafka. If new rows are present, for every tables, it's created the record to publish on Kafka, using the supplied schema. 

### Class TableQuerier
The class executes queries against a specific table. Implementations handle different types of queries: 
* periodic bulk loading
* incremental loads using auto incrementing IDs
* incremental loads using timestamps
* custom queries instead of copying whole tables


## Javadoc
Sooooooon