## Manual installation

Copy `phppre` directory to  `/classes/phing/tasks` in phing installation directory and then register task in file  `defaults.properties` by adding this line to it:
```
phppre=phing.tasks.ext.PHPPre.PHPPreTask
```
, which is in directory `/classes/phing/tasks`.

Now you can use PHPPre as Phing task.