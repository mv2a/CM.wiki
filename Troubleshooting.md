//TODO

###Running the product:
Some weird exception on which says there is something with the nmap4j dependencies:

```
Caused by: java.lang.NoClassDefFoundError: org/nmap4j/data/nmaprun/Host (wrong name: thirdParty/nmap4j/src/main/java/org/nmap4j/data/nmaprun/Host)

```
Solution: Right click on any plugin project >  Plug-in Tools > Update ClassPath > Select all plugins > Finish. 