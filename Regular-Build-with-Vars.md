### Example yml data regular_build_with_vars_v2.yml
```yaml
version: 2
vars:
    vrf_name: SOME_VRF
    the_key_1: one_two
    the_key_2: somekey
    ticket: C123456
data:
-   template: iosxr_base.jinja2
    ticket_number: {{ ticket }}
    devices:
    -   device:
        -   devicename: SOME-ROUTER01
            management_ip: 1.1.1.1
            snmp_servers:
            -   server_ip: 192.168.1.1
                server_key: {{ the_key_1 }}
                vrf: {{ vrf_name }}
                traps: true
                informs: true

            -   server_ip: 192.168.2.1
                server_key: {{ the_key_2 }}
                vrf: {{ vrf_name }}
                traps: true

            -   server_ip: 192.168.3.1
                server_key: {{ the_key_1 }}
                vrf: {{ vrf_name }}
                informs: true

            -   server_ip: 192.168.4.1
                server_key: {{ the_key_1 }}
                traps: true
                informs: true

            -   server_ip: 192.168.5.1
                server_key: {{ the_key_2 }}
                traps: true

            -   server_ip: 192.168.6.1
                server_key: abcdef
                informs: true
```
### The above will produce something like this
```text
Ticket Number: C123456
<SOME-ROUTER01, 1.1.1.1>

snmp-server vrf SOME_VRF
 host 192.168.1.1 traps version 2c one_two
 host 192.168.1.1 informs version 2c one_two
snmp-server vrf SOME_VRF
 host 192.168.2.1 traps version 2c somekey
snmp-server vrf SOME_VRF
 host 192.168.3.1 informs version 2c one_two
snmp-server host 192.168.4.1 traps version 2c one_two
snmp-server host 192.168.4.1 informs version 2c one_two
snmp-server host 192.168.5.1 traps version 2c somekey
snmp-server host 192.168.6.1 informs version 2c abcdef

</SOME-ROUTER01, 1.1.1.1>
```