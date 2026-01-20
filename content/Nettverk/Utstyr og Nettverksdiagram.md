## Ruter og Switching Utstyr:
#### Ruter: 
Dream Machine Pro

Jeg velger å bruke en Unifi Dream Machine Pro siden den gir oss muligheten til å ha en 10G Uplink (den har 2 SFP+ Porter) og den har ganske god firewall løsninger som vi kan bruke for å beskytte nettverket. I tillegg kan den brukes for kameraovervåkning, dette skal vi ikke bruke nå, men det er en fin mulighet å ha i tilfelle bedriften ønsker det i fremtiden.

#### Core Switch:
Pro Max 24 POE (Switch B)

Vår hoved switch blir denne Unifi Pro Max 24 POE modelen. Grunnen til at jeg velger å bruke denne er fordi den har 2.5G porter som våre APer bruker. Denne kobles videre til Switch nr 2, sånn at alle switchene har 10G uplink til ruteren. Denne switchen skal I utgangspunktet kun brukes til APer, og vi har derfor mye rom til å vokse og sette inn nye APer i fremtiden. 

#### User Switch: 
Pro 48 (Switch C)

Dette er switchen som vi skal bruke til å koble opp klient maskinene våres. Den har ikke POE siden klient maskiner trenger ikke denne funksjonaliteten. Den har VELDIG mange porter som ikke kommer til å bli brukt enda, men grunnen til at jeg har valgt denne er fordi at den gir oss 4 SFP+ porter, en av disse portene skal jeg koble videre til Lokal Serveren for å sikre at serveren har en 10G uplink.

#### UPS til Serveren:
Jeg har ikke en UPS til nettverks utstyret, men siden lokal serveren brukes til å håndtere mye data, har jeg en UPS for å sikre at data ikke blir korrupt hvis bygget mister strøm.


## Port Oversikt:
Jeg har delt portene inn i logisike port grupper:

#### AP Ports:
Ports 21-24 på Switch B har Tagged tilgang til VLANS: 111, 20, 30. Og untagged tilgang til VLAN 10 for koblingen til ruteren. Disse portene skal beskyttes med Port Security, for å sikre at kun APer kan koble seg til disse portene. VLAN 20 og 30 er beskyttet med RADIUS authentication.

#### Arbeidsporter: 
Dette gjeller porter som starter med:
- Co-Working 
- Office
- Big Office
Disse portene er beskyttet med RADIUS authentication og gir tilgang til VLAN 20 eller 30. Alle ansatte kan koble seg til disse portene, men kun med sin bedriftsPC.

#### Spesial Porter:
Jeg har en Printer Port, denne skal kobles til printeren ved siden av server racken, denne står på VLAN 11. Den er beskyttet med MAC Port Security

Port 52 på switch C brukes til å koble til lokal serveren. Den skal stå Untagged på VLAN 30, og bruker IKKE RADIUS authentication, dermed har den direkte tilgang til nettet. Den skal også ha tagged tilgang til VLAN 10, siden den må snakke med ruteren for RADIUS authentication. 

Port 48 på switch C brukes til å koble til UPSen til serveren, den står på VLAN 10.

## Nettverks diagram:

Jeg har brukt UI Designer for å lage diagrammet mitt. Dette er en programvare som jeg er godt kjent med. Den gir deg en oversikt over alle koblingene på nettverket mitt og er interaktiv.

Vennligst merk at APene skal ikke kobles direkte til switchen, den skal bruke en av celing eller vegg portene, men dette vises ikke i diagrammet.
https://design.ui.com/share/226a3301-b88b-4bfc-b680-85c354f67306?key=a2f9f47b-4c38-4653-8fce-0d9cb9d2fd36