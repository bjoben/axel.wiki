#summary Loggning och spårning

= Loggning =

== Systemloggar ==

Alla delar i Axel (utvecklade under detta projekt) använder sig av [http://www.slf4j.org/ SLF4J] och i första hand log4j.

Axel-specifika logg-namn börjar på "`se.inera.axel.`"

Defaultinställningarna:

  * Loggar på info-nivå
  * Karaf: loggar till en rullande fil `${karaf.data}/log/axel.log`
  * Karaf: loggar till osgi:s log service
  * Tomcat: loggar till konsollen dvs `catalina.out`

Det finns tankar på att införa [http://wiki.apache.org/logging-log4j/NDCvsMDC MDC- och/eller NDC]-loggning baserat på process-steg och transaktionsid för att kunna följa flöden i systemloggarna, men ingenting är infört än.

Fel från alla subsystem loggas på ERROR-nivån och WARN-nivån bereonde på hur allvarligt felet är.

== Transaktionsloggar ==

Generella auditloggar som loggar alla tjänsteanrop på alla interface med trafikdata och innehåll är ännu inte infört. 

=== SHS Broker ===
SHS-servern loggar sina asynkrona och synkrona meddelandeflöden i en databas för att kunna hantera de asynkrona use-casen i enlighet med SHS-specen. Även de synkrona transaktionerna sparas. 

Felaktiga transaktioner hanteras separat (i samma databas).

Det finns (snart) även en arkiveringsfunktion som rensar meddelanden efter olika regler och schemaläggningar.

Se vidare beskrivningen av [ShsImplementationsVy#Meddelandedatabas meddelandedatabasen].

=== RIV/SHS-brygga ===

Systemloggarna loggar viss information om att anrop görs och i de fall de routas in i SHS så kan man spåra trafiken.

Dock loggas alla fel detaljerat i systemloggarna.