Vorbereitung
* Es sollte ein Ubuntu 16.04 verwendet werden.
* Installieren Sie cURL
*	Installieren Sie Go in der Version >= 1.9
*	Installieren Sie die Communitiy Edition von Docker und Docker-Compose
*	Installieren Sie Node.js in der Version 9.11.1 und npm in der Version 6.0.0
Die Abhängigkeiten können zu starken Problemen führen und sollten deswegen befolgt werden.

Für den ersten Start folgenden Befehl im Ordner Main-Hyperledger ausführen
`./bookandblockhyperledgerstartscript.sh build`

für weitere Befehle wie Beispielsweise starten, stoppen und zerstören der Blockchain siehe die Befehlstabelle aus der ReadMe

* erstellen ->	build
* starten ->	start
* stopen ->	stop
* löschen ->	destroy

`./bookandblockhyperledgerstartscript.sh [Befehl]`

Die Befehle sind je nach Situation (Neustart, Stop etc.) entsprechend anzuwenden.

Der Server ist derzeit unter der öffentlichen IP 129.187.110.174 zu erreichen. Die Installation und Konfiguration des bestehenden Hyperledger Projekts sind durchgeführt worden und somit zugänglich.
Die ReST-Schnittstelle ist unter: http://129.187.110.174:3000/explorer/ zugänglich.
Zur Nutzung und Erprobung wird weitergehend auf: https://github.com/hyperledger/fabric-sdk-rest verwiesen.
 
Der Chaincode hat folgende Felder

type offer struct {
	OfferId    int64   `json:"offerId"`
	Price      float64 `json:"price"`
	CheckIn    string  `json:"checkIn"`
	CheckOut   string  `json:"checkOut"`
	ObjectName string  `json:"objectName"`
	OwnerName  string  `json:"ownerName"`
	TenantPk   string  `json:"tenantPk"`
	LandlordPk string  `json:"landlordPk"`
	CheckInM   string  `json:"checkInM"`
	CheckOutM  string  `json:"checkOutM"`
}

Das ReadMe oder der Chaincode direkt verweisen auf mögliche Funtionen
* Bezeichnung ->	Chaincode funktion
* Angebot anlegen -> 	insertOffer
* Angebot löschen ->	delete
* Angebot über seine Id finden -> 	getOffer
* Angebote über Public Key suchen -> 	queryOffersByPk
* Anzeigen der Historie -> 	getHistoryForOffer

Die geteilte Nutzung des Hyperledger Projektes wurde hiermit ermöglicht. Die Installation und Konfiguration geschah entsprechend Installations- und Konfigurationsanleitung.
Weitergehend wird das ReadMe verfügbar unter: https://github.com/darenegade/BookNBlock/tree/master/Hyperledger empfohlen, welches auch eine Sektion Troubleshooting enthält.

