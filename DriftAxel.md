#summary Instruktioner för installation, drift och förvaltning.

= Driftinstruktioner =

Axels olika komponenter kan installeras och köras i olika typer av applikationsservrar, och handhavandet skiljer sig därför åt.
På det stora hela är dock mycket likt mellan de olika miljöerna.

Axel är i första hand utvecklat och designat utifrån en [http://en.wikipedia.org/wiki/OSGi OSGi-miljö] med [http://karaf.apache.org/ Apache Karaf], såsom t.ex. [http://servicemix.apache.org/ Apache ServiceMix], [http://www.redhat.com/products/jbossenterprisemiddleware/fuse/ RedHat JBoss Fuse], [http://www.talend.com/products/esb Talend ESB] etc, så för att få maximal nytta av de komponenter och integrationspriniciper vi utgått ifrån så rekommenderas en sådan miljö.

Vissa komponenter ([ArkitekturShs SHS], [ArkitekturRivShsBryggan RIV/SHS-brygga]) är också färdigpaketerade i WAR-filer som ska vara färdiga att deploya i [http://tomcat.apache.org/ Apache Tomcat] eller någon annan liknande applikationsserver.

De komponenter som Axel är uppbyggd av (framförallt olika konverterare, shs-protokollsadaptrar, shs-kommanderadsklienter och liknande) kan användas fristående av utvecklare och kan paketeras i komponenter som deployas i Axel eller i egna projekt. Se [AxelIntegrationsUtveckling Utvecklar-instruktionerna].

= Dokumentets delar =

Dokumentet är uppdelat i följande delar:
  * [AxelInstallation Installation]
  * [AxelKonfiguration Konfiguration]
  * [AxelInstallationsVerifiering Verifiering]
  * [AxelLoggning Loggning]
  * [AxelOvervakning Övervakning]
  * [AxelBackup Backup]
  * [AxelRutinUnderhall Rutinunderhåll]
  * [AxelAdministration Web console]