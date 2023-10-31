# Alert Manager :

The alertmanager will send alerting to email / teams, ... 
The configuration is stored in the file alertmanager.yml

### route 

specify the receiver to use depending on severity, group, ...

Receiver specify the alerting solution :
*  slack with webhook ;
*  email with smtp info ;
...

## templates
can be used to have a personnalized message

## Alert Rules

The alert rules are not managed by container, it's prometheus that manage it.

Alert Rule files 

the alert rule file define the expression to match and the message to associate with the alert :
for example : if the device is offline for more than 45s, an alert will be send wit hseverity "major"
```
    - alert: InstanceDown
        expr: up < 1
        for: 45s
        labels:
          severity: Major
        annotations:
          summary: '{{ $labels.instance }} is offline (unreachable)'
```