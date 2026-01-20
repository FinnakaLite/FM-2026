For nettverkssikkerhet skal vi bruke 3 løsninger. 

## 1. MAC Port Security
VLANS: 11

MAC-adressebasert port sikkerhet er en veldig grunnleggende form for sikkerhet der bare én MAC-adresse har lov til å koble til en bestemt port. Dette vil bli brukt på VLAN 11, slik at porter i konferanserom og skrivere sikres slik at bare én spesifikk enhet kan kobles til den porten.

## 2. WPA2 PSK 
VLAN: 111

WPA2 PSK er en enkel, men sikker form for wifi-beskyttelse. Du skriver bare inn et passord og kobler deg til nettverket. Dette vil kun bli brukt på gjeste nettverket, da konsekvensene av å ha en dårlig aktør på dette nettverket er mye lavere ettersom enheter ikke har tilgang til lokal trafikk. Dette kobles ikke opp mot RADIUS

## 3. WPA3 Entreprise + RADIUS Certificate
VLAN: 20, 30 

WPA3 er en oppgradert versjon av WPA2, men enheter produsert før 2018 støtter ofte ikke denne sikkerhets protokollen. Jeg velger forsatt å bruke WPA3 på Arbeids nettverkene, siden hvis PCene ikke støtter WPA3, da burde de sikkert oppgraderes likevel. 

På lokal serveren vår har vi en Windows Server VM som er koblet opp mot Entra ID med Entra Connect. Denne serveren har rollen NPS, dette gjør det mulig å bruke Entra ID credentials gjennom RADIUS authentication.

Men vi vil KUN at bedriftspcene skal kunne bruke nettet. Derfor deler vi ut et RADIUS certificate til alle bedriftspcene gjennom Intune. 

RADIUS Authenticasjoen virker både på Wifi og på fysiske nettverksporter. Dermed kan en ansatt sitte hvor som helst på kontoret og koble seg til riktig nett uten at de må velge noe selv. Se på diagrammet nedenfor for informasjon om hvordan authetnikasjonsflyten virker. ![[download (1).png]]Start Connection gjeller både når brukeren kobler seg til Nordlys AS nettverket, og når de kobler seg til en av de Fyskiske portene ved Ansatt pultene.

# Brannmur Regler:
### Tilgang til VLAN 11:
Begge arbeidsnettene trenger tilgang til VLAN 11, dermed har begge nettverkene tilgang dette nettet. Men til å forhindre at VLAN 11 blir brukt til å sende informasjon mellom VLAN 20 og 30, er det bare lov med traffik ut fra VLAN 11, når det gjeller et svar på en request fra VLAN 20 eller 30. VLAN 11 kan ikke "Starte Samtalen".
### Gjestenett (VLAN 111):
Gjestenettet har vanelig tilgang til WAN, men alle enhetene har ikke tilgang til å snakke med hverandre selv om de er på samme nett.
### Tilgang til Config Siden til Ruteren:
Alle VLANS bortsett fra VLAN 10 skal IKKE ha tilgang til å åpne ruteren sin config side. Dette betyr i praksis at enhetene på nettverkene kan kun snakke med ruteren når det gjeller RADIUS Authenticasjon, DHCP, eller NAT. 