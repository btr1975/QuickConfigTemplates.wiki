### This is used to keep your vars in a separate file for use in a Vars build

### Example vars.yml file data
```yaml
vars:
    interface: Eth1/21
    dot1q_tag: 400
    interface_description: Something to say 
```

### Example using the vars.yml
```yaml
---
version: 2
{% include "vars.yml" %}

data:
-   template: nxos_base.jinja2
    devices:
    -   device:
        -   devicename: SOME_NXOS_DEVICE
            management_ip: 
            routed_interfaces:
            -   interface: {{ interface }}.{{ dot1q_tag }}
                description: {{ interface_description }}
                ip: 10.1.1.0
                mask: 31
                tag: {{ dot1q_tag }}
```