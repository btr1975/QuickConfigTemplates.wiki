A remote build uses a QuickConfigTemplates-Server **comming soon**.  There is a development server built into QuickConfigTemplates.  You start it by using the run_server option.  It defaults to running http://<i></i>127.0.0.1:5000, using URI /qct/api/v1.  There are 2 ways to use a remote build, the REST client will decide what is done.

1. The first way uses the same format as a typical yaml format for QCT, but it takes the yaml that is produced, and sends it 
   to a remote server to build the config.  This will allow you to store custom templates centrally so you can have a team 
   of people using them. [Example](https://github.com/btr1975/QuickConfigTemplates/wiki/Remote-Build-Standard-YAML)

2. The second uses a remote yaml template.  So you make the vars yaml locally and send it to a remote server to build.  This 
   will allow you to fill in what you want hard set of your yaml templates, and fill in the vars with the data you send. 
   This will also allow you to store custom templates centrally so you can have a team of people using them
   [Example](https://github.com/btr1975/QuickConfigTemplates/wiki/Remote-Build-Remote-YAML-Template)