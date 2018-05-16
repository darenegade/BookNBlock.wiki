# Architektur der Anwendung

Im Folgenden wird die Architektur der BookNBlock Anwendung näher beschrieben. BookNBlock ist eine Serverless App. Das bedeutet, der komplette Datenfluss und die Interaktion geschieht ausschließlich zwischen dem Client und der Blockchain. 

## Client Architektur
![Client Architektur](https://user-images.githubusercontent.com/11573214/39212237-67bd03e2-480e-11e8-9967-f7c6bee279bd.jpg)

Zur besseren Übersicht und um verschiednene Bereiche der Anwendung parallel entwickeln zu können, wird der Client in drei verschiedene Layer unterteilt. 

### Userinterface Layer 
Eine Angular 5 Applikation bietet die Möglichkeiten Zimmer zur Vermietung anzubieten und ein Zimmer zu buchen. Die Applikation ist der zentrale Marktplatz für die Vermietung und das Mieten von Zimmern.

### Blockchain Services Layer
Aus Gründen der Skalierbarkeit und Ausfallsicherheit werden verschiedene Blockchain Services verwendet, um aus dem User Interface mit der Blockchain zu interagieren. Jeder Service befasst sich mit einer definierten Fachlichkeit. Weitere Services sind denkbar. Zum jetztigen Zeitpunkt sind die folgenden Services geplant: 

* __Query Service__ ist verantwortlich um Informationen von der Blockchain abzufragen 
* __Transact Service__ ist verantwortlich für das Erstellen von Transaktionen in die Blockchain
* __Message Interface Service__ ist verantwortlich für das Senden von OpenDoorMessages über das Ethereum Netzwerk um die Tür eines Zimmers zu öffnen

### Blockchain Connection Layer 
Um die tatsächlichen Zugriffe auf die Blockchain zu kapslen, wird ein __Generic Blockchain Connector__ verwendet. 
Dieser bietet eine einheitliche Schnittstelle, da unsere Anwendung mit zwei verschiedenen Blockchain Technologien (Ethereum und Hyperledger) verwendet werden kann.
Die Interaktion mit der Ethereum Blockchain wird mittels **Web3** realisiert. Der Zugriff auf die Hyperledger Blockchain mittels **REST**. Zudem wird ein Message Mechanismus für jede Blockchain Technologie bereitgestellt. Im Falle Ethereum wird **Whisper** verwendet, für Hyperledger ist zu diesem Zeitpunkt noch nicht genau klar, welches Protokoll verwendet wird. 

## Architektur Tür 
![Tür Architektur](https://user-images.githubusercontent.com/11573214/39212327-b7d4ecbe-480e-11e8-8fea-19c957350c2c.jpg)

Die Details zu [OpenDoor Message](https://github.com/darenegade/BookNBlock/wiki/How-to-open-the-door) sind hier gelistet.