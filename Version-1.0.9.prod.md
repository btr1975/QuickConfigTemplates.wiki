### YAML Format
* You can now include a vars section in your yml to then fill the variable in you yml

```yaml
--- # yml example 1
version: 2
vars:
    var_name1: something1
    var_name2: something2
data:
-   template: iosxr_base.jinja2
    ticket_number: {{ var_name1 }}
    devices:
    -   device:
        -   devicename: {{ var_name2 }}
            management_ip: 1.1.1.1

```