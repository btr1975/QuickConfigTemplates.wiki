Create a yml file in the yaml directory, you can figure out what is needed for variables by looking at the [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates) in the [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates) directory.  For this example you can see the base [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates) is iosxr_base.jinja2, if you look at that [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates) you can follow it along to the child [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates).  There is example data in all the [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates).

1. Create yml file for your config.
2. Use the cli to run a build, something like this "python QuickConfigTemplates regular_build regular_build_v2.yml -c" this is dependent on if you are running from source, or compiled, compiled will look something like this "QuickConfigTemplates regular_build regular_build_v2.yml -c"

### Example data, regular_build_v2.yml
```yaml
---
version: 2
data:
-   template: iosxr_base.jinja2
    ticket_number: TKTNUMBER01
    devices:
    -   device:
        -   devicename: SOME-ROUTER01
            management_ip: 1.1.1.1
            snmp_servers:
            -   server_ip: 192.168.1.1
                server_key: somekey
                vrf: VRF_NAME
                traps: true
                informs: true

            -   server_ip: 192.168.2.1
                server_key: somekey
                vrf: VRF_NAME
                traps: true

            -   server_ip: 192.168.3.1
                server_key: somekey
                vrf: VRF_NAME
                informs: true

            -   server_ip: 192.168.4.1
                server_key: somekey
                traps: true
                informs: true

            -   server_ip: 192.168.5.1
                server_key: somekey
                traps: true

            -   server_ip: 192.168.6.1
                server_key: somekey
                informs: true
    -   device:
        -   devicename: SOME-ROUTER02
            management_ip: 1.1.1.1
            snmp_servers:
            -   server_ip: 192.168.1.1
                server_key: somekey
                vrf: VRF_NAME
                traps: true
                informs: true

            -   server_ip: 192.168.2.1
                server_key: somekey
                vrf: VRF_NAME
                traps: true

            -   server_ip: 192.168.3.1
                server_key: somekey
                vrf: VRF_NAME
                informs: true

            -   server_ip: 192.168.4.1
                server_key: somekey
                traps: true
                informs: true

            -   server_ip: 192.168.5.1
                server_key: somekey
                traps: true

            -   server_ip: 192.168.6.1
                server_key: somekey
                informs: true

```
### The above will produce something like this
```text
Ticket Number: TKTNUMBER01
<SOME-ROUTER01, 1.1.1.1>

snmp-server vrf VRF_NAME
 host 192.168.1.1 traps version 2c somekey
 host 192.168.1.1 informs version 2c somekey
snmp-server vrf VRF_NAME
 host 192.168.2.1 traps version 2c somekey
snmp-server vrf VRF_NAME
 host 192.168.3.1 informs version 2c somekey
snmp-server host 192.168.4.1 traps version 2c somekey
snmp-server host 192.168.4.1 informs version 2c somekey
snmp-server host 192.168.5.1 traps version 2c somekey
snmp-server host 192.168.6.1 informs version 2c somekey

</SOME-ROUTER01, 1.1.1.1>

<SOME-ROUTER02, 1.1.1.1>

snmp-server vrf VRF_NAME
 host 192.168.1.1 traps version 2c somekey
 host 192.168.1.1 informs version 2c somekey
snmp-server vrf VRF_NAME
 host 192.168.2.1 traps version 2c somekey
snmp-server vrf VRF_NAME
 host 192.168.3.1 informs version 2c somekey
snmp-server host 192.168.4.1 traps version 2c somekey
snmp-server host 192.168.4.1 informs version 2c somekey
snmp-server host 192.168.5.1 traps version 2c somekey
snmp-server host 192.168.6.1 informs version 2c somekey

</SOME-ROUTER02, 1.1.1.1>
```