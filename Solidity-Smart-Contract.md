# Solidity 

## Ethereum 
Smart Contracts sind spezielle Accounts in der Ethereum Blockchain. Sie enthalten Funktionen und können mit anderen Verträgen interagieren, Entscheidungen treffen, Daten speichern und Ehter an andere senden. Verträge werden von ihren Ersteller definiert, aber ihre Ausführung und damit auch die von ihnen angebotenen Methoden werden vom Ethereum-Netzwerk selbst ausgeführt. Solange das das gesamte Netzwerk exisitiert, exisitieren auch die Verträge. Diese können allerdings auch so programmiert sein, dass sie sich selbst zerstören. 

## Smart Contracts mit Solidity

Ein Vertrag im Sinne von Solidity ist eine Sammlung von Code (die Funktionen) und Daten (der aktuelle Zustand) die sich auf einer bestimmten Adresse in der Ethereum Blockchain befinden.

## Präsentation Testen mit Solidity:
https://docs.google.com/presentation/d/10efXc5Gypk8jqxym_NPXqlUXw7P2uBjkfhAocQdZU6o/edit?usp=sharing

## Schnittstellen
1. `insertOffer(uint price, string ownerName, .....)` mit sämtlichen Parametern eines Angebotes aus dem Datenmodell
2. `deleteOffer(uint offerID)`
3. `rentAnOffer(uint checkIn, uint checkOut, .....)` mit sämtlichen Parametern einer Buchung aus dem  Datenmodell
4. `getOfferIDs() return uint[]`
5. `getFreeOfferIDs(uint256 from, uint256 to) return uint[]`
6. `getOffer(uint offerID) return (uint price, string ownerName, .....)`
7. `getBookingIDsForOffer(uint offerID) return uint`
8. `getBooking(uint bookingID) return (uint checkIn, uint checkOut, .....)`
9. `isAllowedAt(uint bookingID, address renterID, uint256 time) return bool`

## Einfach mal ausprobieren!

Zum Testen und ausprobieren habe ich eine private Ehtereum Blockchain benutzt ([Ganache](http://truffleframework.com/ganache/)) und das Framework Truffle (http://truffleframework.com/). Den Code findet ihr im Ordner _first-try-truffle_

1. Installieren des Frameworks 
`npm install -g truffle`
2. [Ganache](http://truffleframework.com/ganache/) herunterladen und installieren 
3. Truffle bietet sogenannte boxes ([Truffle Boxes](http://truffleframework.com/boxes/)). Das sind vorgefertige Truffle Projekte. `truffle unbox <nameOfBox>`
4. Smart contract with [Solidity](https://solidity.readthedocs.io/en/v0.4.23/index.html)