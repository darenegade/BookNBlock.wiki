## UPDATE:
Ich habe einen MQTT Broker in der GoogleCloud installiert, er ist **(noch nicht)** über `104.196.103.14:????` erreichbar. Wenn noch mehr Anwendung in der Cloud gehostet werden sollen einfach mir (Max) schreiben.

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

IP des MQTT Brokers: `104.196.103.14:????`

```
Adresse: URL des MQTT Brokers
Topic
``` 
`renterID`: hier der PublicKey des Mieters, sprich identisch mit `renterPK`.

Zusaätlich muss die Nachricht beim MQTT Protokoll, teilweise signiert werden. 
```
{
  "doorID": "Die ID der Tür",
  "renterPK": "Pk des Mieters (der die Nachricht verschickt)"
  "timestamp": "UNIX in ms",                                     | dieser Teil ist Signiert mit dem PrivateKey des Mietsers
  "renterID": "ID des Mieters (der die Nachricht verschickt)",   | die Werte werden hier mit ',' separiert
}
```

Die Signierte Nachricht schaut wie folgend aus:

```
{
  "doorID": "Die ID der Tür",
  "renterPK": "Pk des Mieters (der die Nachricht verschickt)"
  "payload": Signierter Hash mit 'timestamp' und 'renterID' und Komma separiert
}
```