# SNMP Exporter 

The way to use snmp with prometheus is different than a standard software like nagios.
The idea with prometheus is :
- querying all the SNMP entries of your device ;
- select the one you want to keep ;
- enter the entries in the "generator.yml" + name of the module (Switch, firewall, wifi, ...);
- provide the MIB files of the devices (switch use standard MIBS but firewall or WiFi can use specific Mibs)
- lauch the generator VM to create the snmp.yml.

If you have standard needs, you can use the snmp.yml file provide in the code.

for other device, make a snmpwalk :

```
snmpwalk -c public 192.168.1.3
> SNMPv2-MIB::sysDescr.0 = STRING: 3Com OfficeConnect Managed Gb PoE
> SNMPv2-MIB::sysObjectID.0 = OID: SNMPv2-SMI::enterprises.43.1.8.64
> DISMAN-EVENT-MIB::sysUpTimeInstance = Timeticks: (33145310) 3 days, 20:04:13.10
> SNMPv2-MIB::sysContact.0 = STRING:
> SNMPv2-MIB::sysName.0 = STRING: MLC-BUREAU
> SNMPv2-MIB::sysLocation.0 = STRING:
> SNMPv2-MIB::sysServices.0 = INTEGER: 2
> SNMPv2-MIB::sysORLastChange.0 = Timeticks: (0) 0:00:00.00
> SNMPv2-MIB::sysORID.1 = OID: SNMPv2-SMI::enterprises.89.73
> SNMPv2-MIB::sysORDescr.1 = STRING: RS capabilities
> SNMPv2-MIB::sysORUpTime.1 = Timeticks: (0) 0:00:00.00
> IF-MIB::ifNumber.0 = INTEGER: 19
> IF-MIB::ifIndex.1 = INTEGER: 1
> IF-MIB::ifIndex.2 = INTEGER: 2
> IF-MIB::ifIndex.3 = INTEGER: 3
```

## SNMP.YML :

The snmp exporter is a container that query devices in SNMP with pre-loaded modules ;
The modules are described in the snmp.yml ;
Each module come with a name + snmp parameters to keep + MIB info for each parameter.

Example :
```
switches:
  walk:
  - 1.3.6.1.2.1.2.2.1.13
  - 1.3.6.1.2.1.2.2.1.14
  - 1.3.6.1.2.1.2.2.1.15
  get:
  - 1.3.6.1.2.1.1.3.0
  metrics:
  - name: sysUpTime
    oid: 1.3.6.1.2.1.1.3
    type: gauge
    help: The time (in hundredths of a second) since the network management portion
      of the system was last re-initialized. - 1.3.6.1.2.1.1.3
  .......
  ....... 
  version: 2
  max_repetitions: 25
  retries: 5
  timeout: 5s
  auth:
    community: public
    security_level: noAuthNoPriv
    auth_protocol: MD5
    priv_protocol: DES
```


When opening the URL http://IP_OF_SERVER_CONTAINER:9116, you can see the config + modules available on container.

![image](https://github.com/Martoni74/WLPC2024/assets/46283165/e6cc5fbe-655a-4de3-8007-c0390cbba740)
