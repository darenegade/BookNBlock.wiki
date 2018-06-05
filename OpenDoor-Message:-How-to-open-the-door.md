### UPDATE:
**Server ist aktuell abgeschaltet.** Lokale Installation ist nicht schwer ([Doku](https://mosquitto.org/download/)).

### UPDATE:
Ich habe einen MQTT Broker in der GoogleCloud installiert, er ist über `104.196.103.14:1883` erreichbar. Wenn noch mehr Anwendung in der Cloud gehostet werden sollen einfach mir (Max) schreiben.

Für Linux Systeme ihr könnt euch mit `apt-get install mosquitto-clients` einen Client installieren um zu testen und debuggen.

Subscribe:
`mosquitto_sub -h 104.196.103.14 -t test`

Publish: 
`mosquitto_pub -h 104.196.103.14 -t test  -m "Hello World"`


# Einführung

Je nach Blockchain wir die Nachricht über verschieden Protokolle verschickt.

Die Nachricht schaut in der Grundstruktur wie folgende aus:

```
{
  "doorID": "Die ID der Tür",
  "renterPK": "PublicKey des Mieters (der die Nachricht verschickt)"
  "timestamp": "UNIX in ms",
  "renterID": "ID des Mieters (der die Nachricht verschickt)",
}
```

# 1. Ethereium:
Die Nachricht wird über Whisper geschickt. 

`renterID`: Entspricht der WalletID

# 2. Hyperledger:
Die Nachricht wird über MQTT verschickt. Dazu sind folgenden Information notwendig:

IP des MQTT Brokers: `104.196.103.14:1883`
Für Linux Systeme ihr könnt euch mit `apt-get install mosquitto-clients` einen Client installieren um zu testen und debuggen.

Subscribe:
`mosquitto_sub -h 104.196.103.14 -t test`

Publish: 
`mosquitto_pub -h 104.196.103.14 -t test  -m "Hello World"`

## Die Nachricht

```
Adresse: URL des MQTT Brokers
Topic: 'door'
``` 
`renterID`: hier der PublicKey des Mieters, sprich identisch mit `renterPK`.

Zusaätlich muss die Nachricht beim MQTT Protokoll, teilweise signiert werden. 
```
{
  "doorID": "Die ID der Tür",
  "renterOID": "Pk des Mieters (der die Nachricht verschickt)"
  "timestamp": "UNIX in ms",                                     | dieser Teil ist Signiert mit dem PrivateKey des Mietsers
  "renterPK": "Der PublicKey Mieters (der die Nachricht verschickt)",   | die Werte werden hier mit ',' separiert
}
```

Die Signierte Nachricht schaut wie folgend aus:

```
{
  "doorID": "Die ID der Tür",
  "renterID": "ID des Mieters (der die Nachricht verschickt)"
  "payload": Signierter Hash mit 'timestamp' und 'renterID' und Komma separiert
}
```