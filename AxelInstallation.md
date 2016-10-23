#summary Installation intro

== Innehåll ==
<wiki:toc max_depth="2" />

Det finns för närvarande ingen officiell release av Inera Axel, så man måste hämta ut källkoden och bygga releasen själv!

== Förberedelser ==

Bestäm först den övergripande [AxelDeployment deploymentkonfigurationen].
Sedan behövs följande förberedas:

=== Programvaror ===
Dessa programvaror krävs för att hämta och bygga Axel:
 * Git - 1.7 eller högre
 * Java - Helst JDK 7 eller bättre
 * Maven - Version 3 eller högre.

För att köra systemtesterna med Fitnesse krävs en korrekt uppsatt testmiljö, vilket inte beskrivs här (ännu).

För att köra och använda Axel (servernn) behövs sedan även:
 * MongoDB - v2.0.4 eller bättre (Se KonfigureraMongoDb)
 * OpenLDAP - Senaste versionen. (Se KonfigureraOpenLdap) eller annan LDAPv3-kompatibel katalogtjänst.

Själva Axel kan köras i någon Java applikationsserver/container av följande slag:
 * Apache Karaf - v2.3.3
 * Apache Tomcat - v6.0.37 eller senare

Observera att vi bara testat med dessa varianter. Självklart borde det fungera i andra kompatibla containers.

=== SHS ===

För SHS-kommunikation krävs även:
 * En serverlegitimation (SSL-certifikat) utfärdat av [https://eid.steria.se/Bestallning/ Steria]
 * Uppläggning i den nationella SHS LDAP-katalogen.

=== RIV ===
För RIV/SHS-kommunikation krävs ett annat certifikat ([http://www.inera.se/TJANSTER--PROJEKT/SITHS/ SITHS]) för att kommunicera med aktuell RIV-endpoint.


== Källkod ==
Om man vill bygga Axel själv, eller inte har tillgång till de färdigbyggda paketeringarna,
är det fritt fram att hämta källkoden från Git-repot:

{{{
# git clone https://code.google.com/p/inera-axel/
}}}

=== Bygg ===

{{{
# cd inera-axel
# mvn clean install
}}}


Förutom att alla komponenter nu finns i det lokala maven-repot så är några färdiga, installerbara och körbara artefakter byggda.


  * För Apache Karaf
    * inera-axel/platforms/karaf/distribution/target/axel-1.0-SNAPSHOT.tar.gz
    * inera-axel/platforms/karaf/features/target/classes/features.xml
  * För Apache Tomcat
    * inera-axel/platforms/war/distribution-war/target/axel-war-1.0-SNAPSHOT.tar.gz


== Installera ==

*Obs*, i dagsläget rekommenderas den Karaf-baserade distributionen då det är den som är mest vältestad.

  * Apache Karaf
    * Se beskrivning för [AxelKarafManual Axel i Apache Karaf] eller
    * Använd den färdiga [AxelKarafManual#Karaf-baserad_Axel-distribution Karaf-baserade distributionen]
  * Apache Tomcat
     * Att köra [AxelTomcat Axel i Apache Tomcat]

== Konfigurera ==

Konfigurering av servern skiljer sig naturligtvis åt beroende på container, vilken [AxelDeployment deploymentkonfiguration] och vilka komponenter man använder men konfigurationsparametrar beskrivs generellt i detta [AxelKonfiguration dokument].

Beskrivning av konfiguration för:
  * [AxelKarafManual#Konfigurera Karaf]
  * [AxelTomcat#Konfigurera Tomcat]