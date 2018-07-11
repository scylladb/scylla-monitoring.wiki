# Upgrading from 1.x to 2.x
## Moving to Prometheus 2.x
Monitoring stack Version 2.0 upgrade the Prometheus version from 1.8 to 2.3. This upgrade is not backward compatible.

Prometheus Migration is cover [here](https://prometheus.io/docs/prometheus/latest/migration/).

Note that when using the docker containers, besides the data migration, the docker permissions were changed. This means that the permissions of the data directory will no longer work.

### Alerting Rules
Note that alerting rules moved to a yaml file format, make sure that all defined rules are taken.