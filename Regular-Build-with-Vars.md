### This is used exactly like a regular build, but you can put variables inside the yml to use in the yml.
Create a yml file in the yaml directory, you can figure out what is needed for variables by looking at the [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates) in the [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates) directory.  For this example you can see the base [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates) is iosxr_base.jinja2, if you look at that [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates) you can follow it along to the child [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates).  There is example data in all the [templates](https://github.com/btr1975/QuickConfigTemplates/tree/master/templates).

1. Create yml file for your config.
2. Use the cli to run a build, something like this "python QuickConfigTemplates regular_build regular_build_with_vars_v2.yml -c" this is dependent on if you are running from source, or compiled, compiled will look something like this "QuickConfigTemplates regular_build regular_build_with_vars_v2.yml -c"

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