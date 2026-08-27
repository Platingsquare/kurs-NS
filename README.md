# kurs-NS
Nätverk och systemintegration kurs repo

## Instruktion
**Laboration 2 – TCP, UDP och observerbar nätverkstrafik**
Uppgift
* Bygg två små kommunikationsflöden för sensordata:
Ett med TCP och ett med UDP. Observera trafiken i Wireshark, testa fel och jämför resultaten med MQTT-flödet från dag 1.
Utgå från de plattformsoberoende C++-exemplen i lärardemonstrationen. Samma server- och klientkod kan
kompileras med Winsock i Windows och POSIX-sockets i Linux genom den gemensamma hjälpheadern.
Funktion och dokumentation är viktigare än kodmängd. En separat Python-version finns endast som alternativ
referens.
**Krav**
* Arbeta i samma grupp och repository som dag 1.
* Använd endast egen eller uttryckligen tillåten labbtrafik i Wireshark.
* Skicka giltig JSON med samma sensorId, value och unit som i caset.
* Använd olika portar för TCP och UDP.
* Dokumentera adresser, portar, protokoll och programmens roller.
* Testa och dokumentera minst ett kommunikationsfel.
* Committa kod och dokumentation utan hemligheter eller paketfångster med olämplig data.
---
## Dag 1

---
## Dag 2
