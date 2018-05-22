# Was ist ein Smart Contract

Smart Contracts werden verwendet, um Geld, Eigentum, Aktien oder etwas von Wert in einer transparenten, konfliktfreien Weise auszutauschen. Sie definieren nicht nur die Regeln und Strafen rund um eine Vereinbarung (in der gleichen Weise wie ein traditioneller Vertrag), sondern sie setzen diese Verpflichtungen auch automatisch durch. Es ist kein Vermittler erforderlich, um einen intelligenten Vertrag abzuschließen.

## Ethereum 

Smart Contracts sind spezielle Accounts in der Ethereum Blockchain. Sie enthalten Funktionen und können mit anderen Verträgen interagieren, Entscheidungen treffen, Daten speichern und Ehter an andere senden. Verträge werden von ihren Ersteller definiert, aber ihre Ausführung und damit auch die von ihnen angebotenen Methoden werden vom Ethereum-Netzwerk selbst ausgeführt. Solange das das gesamte Netzwerk exisitiert, exisitieren auch die Verträge. Diese können allerdings auch so programmiert sein, dass sie sich selbst zerstören. 

## Smart Contracts mit Solidity

Ein Vertrag im Sinne von Solidity ist eine Sammlung von Code (die Funktionen) und Daten (der aktuelle Zustand) die sich auf einer bestimmten Adresse in der Ethereum Blockchain befinden.

// TODO add some describtion here 


## Wie funktioniert ein Smart Contract

Wenn ein Smart Contract im Ethereum-Netzwerk bereitgestellt wurde, kann jeder die Funktionen des Smart-Vertrags aufrufen. Die Funktion kann Sicherheitsmerkmale haben, die Leute davon abhalten, sie zu benutzen.

Der Aufruf einer Funktion auf einem intelligenten Vertrag ähnelt in vielerlei Hinsicht der "normalen" Programmierung.
Der einzige Unterschied besteht darin, dass alle Informationen über den Aufruf in eine Transaktion eingeben werden, dann muss diese unterschreiben werden und wird an das Netzwerk gesendet, um sie auszuführen.

# Schnittstellen Smart Contract (Hyperledger & Ethereum)

// TODO 

# Einfach mal ausprobieren!

Zum Testen und ausprobieren habe ich eine private Ehtereum Blockchain benutzt ([Ganache](http://truffleframework.com/ganache/)) und das Framework Truffle (http://truffleframework.com/). Den Code findet ihr im Ordner _first-try-truffle_

1. Installieren des Frameworks 
`npm install -g truffle`
2. [Ganache](http://truffleframework.com/ganache/) herunterladen und installieren 
3. Truffle bietet sogenannte boxes ([Truffle Boxes](http://truffleframework.com/boxes/)). Das sind vorgefertige Truffle Projekte. `truffle unbox <nameOfBox>`
4. Smart contract with [Solidity](https://solidity.readthedocs.io/en/v0.4.23/index.html)

