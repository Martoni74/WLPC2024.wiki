# Prometheus :

Prometheus use the config file "prometheus.yml".
Description is there :
[Prometheus file guide](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)

## global part

the global part is dedicated to :
- scrape interval and timeout ;
- metrics labeling ;
- alerting ;

## alerting

specify the alertmanager used to send alerts
rule_file specify the rules to use to lauch alerts

## scrape_config

define the target to query + module to use :

### node exporter :
node exporter is easy to configure, just specify the IP / FQDN of devices and the port 9100
it will automatically scrape the metrics from the url **http:// X.X.X.X:9100/metrics**
```
  - job_name: 'MONITORING'     # <-- RPI4 - localhost
    static_configs:
      - targets: ['192.168.30.18:9100']
    scrape_interval: 30s
```
### snmp exporter :
config is described in snmp exporter page.
every job name is linked to a module so you will usually need different jobs for firewall, wifi and switches.

### blackbox :
similar to snmp exporter, you will use different job wether you ping / reach a target via HTTP
compared to node exporter or snmp exporter, you can simplify the target name ;
for example, blackbox will ping the IP of macbook but will use the name "macbook" in metrics for lisibility.
```
    static_configs:
      - targets: 
        - 192.168.237.81,macbook
        - 192.168.30.18,prometheus
```

### mqtt-exporter
another example, mqtt exporter will be considered as a node exporter :
``` 
  - job_name: 'lorawan-ttn'     # <-- TTN EXAMPLE
    static_configs:
      - targets: ['192.168.30.18:9641']
```