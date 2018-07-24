### This is a more complex vars section, it allows for vested information in your variables


### Example Data [Jinja2 Reference](http://jinja.pocoo.org/docs/2.10/templates/)
```yaml
---
version: 2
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