# Architektur der Anwendung

Im Folgenden wird die Architektur der unsere BookNBlock Anwendung. BookNBlock ist eine Serverless App. Das bedeutet, der komplette Datenfluss und die Interaktion geschieht ausschließlich zwischen dem Client und der Blockchain. 

## Client Architektur
![Client Architektur](https://user-images.githubusercontent.com/11573214/39212237-67bd03e2-480e-11e8-9967-f7c6bee279bd.jpg)

### Userinterface Layer 
Eine Angular 5 Applikation bietet die Möglichkeiten Zimmer zur Vermietung anzubieten und ein Zimmer zu buchen. Die Applikation ist der zentrale Marktplatz für die Vermietung und das Mieten von Zimmern.

### Blockchain Services Layer
Aus Gründen der Skalierbarkeit und Ausfallsicherheit werden verschiedene Blockchain Services verwendet, um mit der Blockchain zu interagieren.

* __Query Service__ ist verantwortlich um Informationen von der Blockchain abzufragen 
* __Transact Service__ ist verantwortlich für das Erstellen von Transaktionen in die Blockchain
* __Message Interface Service__ ist verantwortlich für das Senden von OpenDoorMessages über das Ethereum Netzwerk um die Tür eines Zimmers zu öffnen

### Blockchain Connection Layer 
Dieser Layer ist dafür zuständig, um die tatsächlichen Zugriffe auf die Blockchain zu kapslen. Da unsere Anwendung mit zwei verschiednen Blockchain Technologien verwendet werden kann muss ein __Generic Blockchain Connector__ eine einheitliche Schnittstelle zur Verfügung stellen, um sowohl die Ethereum Blockchain als auch die Hyperledger Blockchain verwenden zu können. 
Die Interaktion mit der Ethereum Blockchain wird mit **Web3** realisiert. Der Zugriff auf die Hyperledger Blockchain mittels **REST**. Zudem wird ein Message Mechanismus für jede Blockchain Technologie bereitgestellt. Im Falle Ethereum wird **Whisper** verwendet, für Hyperledger ist zu diesem Zeitpunkt noch nicht genau klar, welches Protokoll verwendet wird. 

## Architektur Tür 
![Tür Architektur](https://user-images.githubusercontent.com/11573214/39212327-b7d4ecbe-480e-11e8-8fea-19c957350c2c.jpg)