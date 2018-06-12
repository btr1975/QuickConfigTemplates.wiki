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
### Using Lists in vars
You can use lists in the vars section by doing the following
1. Create the list of items in vars
2. Create a for loop where you want the data
3. For the variable use the "safe" filter, also notice the "-" in the section
```yaml
---
version: 2
vars:
    test:
    -   interface: E1/1
        description: Host A
    -   interface: E1/2
        description: Host B
    -   interface: E1/3
        description: Host C
data:
-   template: nxos_base.jinja2
    devices:
    -   device:
        -   devicename: device
            vxlan_evpn_l2vnis:
            -   vni: 2001001
                vrf: vrf_a
                vlan: 1001
                ip: 192.168.1.1
                mask: 24
                description: Host/Server facing SVI for vrf_a
                vlan_name: vrf_a
                mcast_group: 239.0.0.1
                interfaces:
                {% for thing in test %}
                -   {{ thing|safe }}
                {% endfor %}
```
### The above will produce something like this
```text
<device>
vlan 1001
  name vrf_a
  vn-segment 2001001

interface nve1
  member vni 2001001
    suppress-arp
    mcast-group 239.0.0.1

interface Vlan1001
  description Host/Server facing SVI for vrf_a
  no shutdown
  vrf member vrf_a
  ip address 192.168.1.1/24
  fabric forwarding mode anycast-gateway

interface E1/1
  description Host A
  switchport access vlan 1001

interface E1/2
  description Host B
  switchport access vlan 1001

interface E1/3
  description Host C
  switchport access vlan 1001

evpn
  vni 2001001 l2
    rd auto
    route-target import auto
    route-target export auto


</device>
```