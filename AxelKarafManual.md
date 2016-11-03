# Axel i Apache Karaf # 

Alla Axels komponenter är OSGi-anpassade och fungerar bra i en sådan container. 

Axel är speciellt anpassad för att användas tillsammans med en [[http://karaf.apache.org/ Karaf]]-baserad container.

## Manuell installation:

 # Se under rubriken Förbedelser i AxelInstallation.
 # Följ instruktionerna för Apache Karaf för att få igång en Karaf-instans.
 # Se till att Karaf är avstängd
 # Installera features-filen:
    * skriv `features:addurl mvn:se.inera.axel.karaf/features/1.0-SNAPSHOT/xml/features` vid karaf-prompten, eller
    * Redigera filen `etc/org.apache.karaf.features.cfg` och lägg till:
    `mvn:se.inera.axel.karaf/features/1.0-SNAPSHOT/xml/features` sist i `featuresRepositories`.

 # döp om etc/jre.properties.cxf till etc/jre.properties
 # Konfigurera, se [[AxelKarafManual#Konfigurera nedan]]
 # Starta sedan med:
```
$ apache-karaf-2.3.3/bin/karaf start
```
 # Installera någon av [[AxelKarafManual#Features features]] som beskrivs i feature-filen.
```
axel> features:install shs-riv
```

Det kommandot installerar [[RivShsBridge RIV SHS Bryggan]] och dess adminkonsoll.


## Karaf-baserad Axel-distribution

Det enklaste sättet att installera en Axel-server är att använda den redan färdiga Axel-distributionen baserad på Apache Karaf.

  # Se under rubriken Förbedelser i QuickStart.
  # Hämta filen `axel-1.0-SNAPSHOT.tar.gz`
  # Packa upp filen på lämpligt ställe.
```
$ tar xvfz axel-1.0-SNAPSHOT.tar.gz -C /opt
```
  # Konfigurera, se [[AxelKarafManual#Konfigurera nedan]]
  # Starta sedan med:
```
$ /opt/axel-1.0-SNAPSHOT/bin/axel start
```
  # Några [[AxelKarafManual#Features features]] är redan installerade och startade.

## Features
Exempel på några KarafFeatures som utgör funktionerna i Axel.

```
axel>feature:list|grep axel
[[installed  ]] [[1.0-SNAPSHOT   ]] riv-ping                              axel-1.0-SNAPSHOT         
[[installed  ]] [[1.0.4.RELEASE  ]] spring-data-mongo                     axel-1.0-SNAPSHOT         
[[installed  ]] [[1.2.0          ]] ehcache-spring-annotations            axel-1.0-SNAPSHOT         
[[installed  ]] [[1.0-SNAPSHOT   ]] shs-core                              axel-1.0-SNAPSHOT         
[[installed  ]] [[1.0-SNAPSHOT   ]] shs-camel                             axel-1.0-SNAPSHOT         
[[installed  ]] [[1.0-SNAPSHOT   ]] shs-broker                            axel-1.0-SNAPSHOT         
[[installed  ]] [[1.0-SNAPSHOT   ]] shs-webconsole                        axel-1.0-SNAPSHOT         
[[installed  ]] [[1.0-SNAPSHOT   ]] shs-riv                               axel-1.0-SNAPSHOT         

```


## Konfigurera

Konfigurationsparametrar beskrivs generellt i detta [[AxelKonfiguration dokument]]. 

För Karaf gäller:

  * Konfigurationsfilerna ligger i `${karaf.home}/etc`
  * Vissa integrationskomponenter ligger i `${karaf.home}/deploy`




För övrigt se konfigurationsmanual för Apache Karaf. 
De viktigaste filerna är:
  * `users.properties` Användare som ska kunna logga in i (hawtio) adminkonsollen samt Karaf shell via SSH.
  * `org.ops4j.pax.logging.cfg` Loggningsinställningar (log4j)