## Verwendung

### Einrichten der Datenbank

Zum Betrieb des PLSQL-Trainers ist eine Oracle-Instanz notwendig. 
Alle vom Trainer benötigten Daten befinden sich im `db` Ordner als Datenbank-Export.

### Konfiguration der Datenbank-Verbindung

Der Server erwartet zur Verbindung eine Konfigurationsdatei mit dem Namen `dbconfig.js` im Order `/app/src/database/`.
Im gleichen Ordner befindet sich eine `dbconfig_template.js`-Datei, die das erwartete Format der Datei enthält und entsprechend kopiert und umbenannt werden kann.

Weitere Beispiele für verschiedene akzeptierte Connection-Strings o.Ä. sind in der offiziellen [Dokumentation der OracleDB-Bibliothek](https://oracle.github.io/node-oracledb/doc/api.html#-151-connection-strings) zu finden.

### Installation der Instant-Client-Treiber

Zur Verbindung mit einer Oracle-Datenbank sind entsprechende Instant-Client Treiber notwendig. 

Bei einer manuellen installation müssen diese auf dem Host-System installiert sein. 

Alternativ können diese automatisch in der Docker-Instanz installiert werden. Hierfür müssen allerdings Linux-Treiber in den entsprechenden Unterordner geladen werden (siehe [/app/oracle](https://github.com/EILD-nrw/plsql-trainer/blob/main/app/oracle/oracle.md) - Versionen für andere Betriebssysteme lassen sich auf der Oracle-Webseite herunterladen).

Aus Lizenzgründen müssen diese manuell von der Oracle-Seite heruntergeladen werden.

### Start des Servers: 

Da für den Betrieb des Servers einige Programme und Dateien notwendig sind, wurde der Server als Docker-Anwendung konzipiert, die alle benötigten Daten automatisch herunterläd und installiert. Daher ist allerdings eine `Docker`-Installation notwendig um den Server wie folgt zu starten:

- Man öffne zunächst den `app`-Ordner in einem Terminal
- Nun lässt sich ein Docker-Container beispielsweise mit `docker build . -t plsql-trainer` bauen
- Und mit `docker run -p 8080:8080 -d plsql-trainer` starten

Alternativ kann der Server auch ohne Docker betrieben werden, allerdings müssen dann die benötigten Oracle-Instant-Client treiber sowie die entsprechenden Dependencies manuell installiert werden (`npm install`).