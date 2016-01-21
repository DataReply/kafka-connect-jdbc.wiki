## Frequently errors

During the normal running of the connector could happen to get into errors. Most frequents of them are:

* **Misconfiguration:** there is something wrong with the configuration pushed through the REST API, check this guide and see the right ones;
* **Async between config:** if the network is too slow could happen that the configuration inside the topic named `connect-configs` will be mixed with the new one pushed inside the connector;
* **Offsets errors:** for internal errors due to Exceptions could happen that the offsets saved into the topic named `connect-offset` becomes wrong;

## Restart the JDBC connector after errors

If a normal restart of the connector service through the command `sudo service supervisorctl restart all` and a new push of the configuration with the REST API doesn't work, we suggest to stop the service with `sudo service supervisorctl stop all` and then delete offsets topic and configuration topic.

