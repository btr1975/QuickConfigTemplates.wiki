```text
usage: QuickConfigTemplates [-h] [-d DEBUG] [-f FOLDER] [-o OUTPUTFILE] [-v]
                            {run_build,pl_create,rm_create,acl_create} ...
QuickConfigTemplates: error: the following arguments are required: a sinlge command please see the -h option
```

```text
usage: QuickConfigTemplates run_build [-h] [-a] [-c] [-j] [-p PACKAGE] [-r]
                                      [-t TYPEFILE] [-y]
                                      [yml_file [yml_file ...]]

positional arguments:
  yml_file              The name of the yml file of your config, not required
                        if you are using the -a option

optional arguments:
  -h, --help            show this help message and exit
  -a, --auto_build      This option uses a csv only to build a config. If you
                        use this option you are also required to use the -t
                        option.
  -c, --config_only     Display the config, do not output to file
  -j, --json            Display the config, in JSON format
  -p PACKAGE, --package PACKAGE
                        The zip filename to output the package to
  -r, --remote          Remote builder
  -t TYPEFILE, --typefile TYPEFILE
                        The filename of the csv for variable replacement
  -y, --yml             Display the config, in YML format
```