## Implementation

De funktioner som finns idag är baserade på [[http://camel.apache.org/ Apache Camel]], och vi har en färdigpaketerad referensplattform baserad på [[http://karaf.apache.org/ Apache Karaf]]. Funktionerna är även färdigpaketerade i WAR-filer, färdiga för t.ex. Apache Tomcat.

Byggstenarna som bygger upp de grundläggande Camel SHS komponenterna som används för att implementera bl.a. funktionerna SHS-server och RIV-SHS bryggan, ska även kunna användas för att göra motsvarande saker i t.ex. [[http://www.mulesoft.org/ Mule ESB]].

För köhantering används ActiveMQ. Dels för att den är relativt välkänd men också för att den ingår i den referensplattformen Axel bygger på. Dvs Apache ServiceMix och Apache Karaf. 
Den används också redan i den målmiljö Axel är tänkt användas i.

För bakomliggande databas för transaktionsmeddelanden, mappningstabeller och viss konfigurationsdata används för tillfället MongoDB eftersom den passar de aktuella användningsfallen utmärkt. 


## Komponenter

=== SHS Server
Se dokument för [[ShsImplementationsVy SHS servern]]

=== RIV/SHS-brygga ===
Se dokument för [[RivShsImplementationsVy RIV/SHS-bryggan]]