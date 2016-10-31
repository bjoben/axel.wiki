# Integrationsutveckling

Integration med Axel SHS görs idag enklast med:

  * [[ShsCamelManual SHS Camel]]
  * [[ShsCmdlineManual SHS kommandoradsklient]]


Axel har några möjligheter att lägga till egna anpassade integrationskomponenter:

  * Apache Karaf
    1. OSGi-bundles
    1. WAR-filer
    1. Deploya [[ShsCamelManual#synkron_plugin Spring- eller OSGi Blueprint-filer]] i Karafs [[AxelKarafManual#Konfigurera deploy-katalog]]
  * Apache Tomcat
    1. WAR-filer
    1. Deploya Spring-filer i SHS-brokerns [[AxelTomcat#Konfigurera  deploy-katalog]].
  * Utnyttja annan applikationsservers/containers möjligheter för att installera och köra komponenter.

## Synkron SHS Plugin / Responder

För att göra en synkron SHS responder måste man konfigurera SHS Brokerns router-modul så att den vet vilka SHS-tjänster som motsvarar vilken responder. Exempel finns på [[ShsImplementationsVy#shs-router shs-router]].