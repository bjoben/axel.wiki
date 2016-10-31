# Logisk vy

## Komponenter

==== SHS Broker ====

En [[ArkitekturShs SHS Server]] enligt v 1.2 av [[SHS SHS]]-specen och officiellt godkänd av Försäkringskassan genom godkända interoptester. 

==== RIV/SHS brygga ====

En [[ArkitekturRivShsBryggan RIV- till SHS]]-brygga som konverterar [[RIV RIV]]-anrop till SHS-anrop och tvärtom.

==== RIV/SSEK brygga ====

En [[ArkitekturRivSsekBryggan RIV- till SSEK]]-brygga som konverterar [[RIV RIV]]-anrop till SSEK-anrop.

==== SHS integrationskomponenter ====

Komponenter för att att bygga integrationer med SHS-protokollet.
För tillfället finns det Java-klient som kan användas i valfri java applikation, en kommandoradsklient samt Camel-komponenter som med fördel används i Apache Camel-baserade integrationsflöden.

## Komponentdiagram

=== JEE ===
Komponenterna här representerade som WAR-filer:

http://wiki.inera-axel.googlecode.com/git/images/Axel%20Tomcat.png

=== OSGi ===

I en OSGi-baserad lösning är del-komponenterna mer synliga.

http://wiki.inera-axel.googlecode.com/git/images/Axel%20Karaf.png