#summary Arkitekturbeskrivning av Axels SHS broker
= Innehåll =
<wiki:toc maxDepth="2" />

= Översikt =

[SHS] används som en säker filöverföring-, och tjänsteanropskanal mellan främst myndigheter. Standarden innehåller beskrivningar av säkerhet, felhantering, kvittohantering och omsändningar mm så att man slipper komma överens om dessa delar för varje enskild kommunikation mellan olika myndigheter och andra organisationer.

Denna implementation följer version 1.2-specifikationen som är mest utbredd i dagsläget.

= Dokumentets delar =

Dokumentet är indelat i följande delar:
  * [ShsExempel Exempel] 
  * [ShsArkitekturellaKrav Arkitekturella krav] 
  * [ShsSystemSamverkan Systemsamverkan] 
  * [ShsAnvandningsfall Användningsfall]
  * [ShsLogiskVy Logisk vy]
  * [ShsImplementationsVy Implementationsvy]
  * [ShsDeployment Deploymentvy]