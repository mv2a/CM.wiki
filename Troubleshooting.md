###Running the product in Eclipse:
Some weird exception on which says there is something wrong with the nmap4j dependency:

```
Caused by: java.lang.NoClassDefFoundError: org/nmap4j/data/nmaprun/Host (wrong name: thirdParty/nmap4j/src/main/java/org/nmap4j/data/nmaprun/Host)

```
_Solution:_
 - Right click on any project > Maven > Update Project > Make sure that all modules are ticked > OK. 
 - Right click on any plugin project >  Plug-in Tools > Update ClassPath > Select all plugins > Finish. 