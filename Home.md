Welcome to the staircase wiki.

# Troubleshooting

1. Staircase server pauses at startup and then fails to launch, producing the following exception:

```org.flywaydb.core.internal.util.VersionPrinter - Flyway 3.2 by Boxfuse
clojure.lang.ExceptionInfo: Error in component :db in system com.stuartsierra.component.SystemMap calling #'com.stuartsierra.component/start
Caused by: com.mchange.v2.resourcepool.CannotAcquireResourceException: A ResourcePool could not acquire a resource from its primary factory or source.```

Depending on your configuration, it is possible that Postgresql is ignoring local connections.

```bash
$ sudo nano /etc/postgresql/9.3/main/pg_hba.conf
```
Modify or add a line to support trust authentication locally:
```bash
host     all    172.0.0.1/32    trust
```

For security reasons you may choose to restrict the above configuration to a single user rather than "all".