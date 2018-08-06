The following would be run with run_build using option -r

#### What is happening when it runs
1. The data is sent to the server.
2. The server looks up the template.
3. The server builds the config.

### Example Data, test.yml
```yaml
---
version: 2
remote_build_server_yaml_template: subint.yml
vars:
    bgp_as: 65412
    devices:
    -   name: DEVICE-1
        ip: 192.168.1.1
        interfaces:
        -   interface: E1/1
            description: This is a test
            ip: 1.1.1.1
            mask: 31
            tag: 100
        bgp_neighbors:
        -   neighbor_ip: 1.1.1.0
            neighbor_bgp_as: 1234
            neighbor_bgp_description: test
            route_map_in: RM-TEST-IN
            route_map_out: RM-TEST-OUT
            
    -   name: DEVICE-2
        ip: 192.168.1.2
        interfaces:
        -   interface: E1/1
            description: This is a test
            ip: 1.1.1.3
            mask: 31
            tag: 100
        bgp_neighbors:
        -   neighbor_ip: 1.1.1.2
            neighbor_bgp_as: 1234
            neighbor_bgp_description: test
            route_map_in: RM-TEST-IN
            route_map_out: RM-TEST-OUT
```

### Example YAML Template subint.yml, Located on Server
```yaml
---
version: 2
data:
-   template: nxos_base.jinja2
    devices:
    -   device:
    {% for device in devices %}
        -   devicename: {{ device.name }}
            management_ip: {{ device.ip }}
            routed_interfaces:
            {% for interface in device.interfaces %}
            -   interface: {{ interface.interface }}.{{ interface.tag }}
                description: {{ interface.description }}
                ip: {{ interface.ip }}
                mask: {{ interface.mask }}
                tag: {{ interface.tag }}
            {% endfor %}
                
            bgp:
                bgp_as: {{ bgp_as }}
                neighbors:
                {% for bgp_neighbor in device.bgp_neighbors %}
                -   neighbor: {{ bgp_neighbor.neighbor_ip }}
                    neighbor_as: {{ bgp_neighbor.neighbor_bgp_as }}
                    neighbor_description: {{ bgp_neighbor.neighbor_bgp_description }}
                    neighbor_timers:
                        keep_alive: 7
                        hold_time: 21
                    neighbor_route_maps:
                        route_map_in: {{ bgp_neighbor.route_map_in }}
                        route_map_out: {{ bgp_neighbor.route_map_out }}
                {% endfor %}
                
    {% endfor %}
```

### The above will produce something like this
```text
<DEVICE-1, 192.168.1.1>
interface E1/1.100
 description This is a test
 encapsulation dot1q 100
 no switchport
 no ip redirects
 ip address 1.1.1.1/31

router bgp 65412
  neighbor 1.1.1.0
    remote-as 1234
    description test
    timers 7 21
    address-family ipv4 unicast
      send-community
      route-map RM-TEST-IN in
      route-map RM-TEST-OUT out

</DEVICE-1, 192.168.1.1>

<DEVICE-2, 192.168.1.2>
interface E1/1.100
 description This is a test
 encapsulation dot1q 100
 no switchport
 no ip redirects
 ip address 1.1.1.3/31

router bgp 65412
  neighbor 1.1.1.2
    remote-as 1234
    description test
    timers 7 21
    address-family ipv4 unicast
      send-community
      route-map RM-TEST-IN in
      route-map RM-TEST-OUT out

</DEVICE-2, 192.168.1.2>
```

