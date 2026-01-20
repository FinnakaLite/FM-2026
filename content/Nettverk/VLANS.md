Jeg skal dele nettverket opp i 5 VLANS. VLAN 1 skal IKKE brukes på grunn av sikkerhet. Det er mange gode sikkerhets grunner til dette, men det kan du finne mer info om her: [security - Why should the native VLAN never be used? - Network Engineering Stack Exchange](https://networkengineering.stackexchange.com/questions/32737/why-should-the-native-vlan-never-be-used/32740)

## VLAN 10 - Administrasjon:
Administrasjons nettverket vil kun bli brukt til at APer, svitsjer og annen infrastruktur skal kommunisere med hverandre. Ingen brukere vil være til stede på dette nettverket. Brannmur regler vil bli satt opp for å forhindre kommunikasjon med dette nettverket på noen måte.

## VLAN 11 - Felles Resurser:
Dette nettverket skal inneholde resurser som brukes av alle teamene. Dette inneholder Printere, Smartboards, Møterom ect. Alle portene som står åpen på dette VLANet skal bruke Port Security. Dette betyr at bare EN enhet, med riktig MAC adresse får lov til å koble seg opp til den porten.

## VLAN 20 - Rådgivning & Administrasjon:
Dette nettverket vil inneholde alle som jobber i Rådgivnings avdelingen, og personer som jobber i administrative roller som regnskap. Dette vil være et sikkert nettverk som vi ikke ønsker at noen upålitelige personer skal være logget på. 

## VLAN 30 - Dataanalyse 
Dataanalyse teamet vil ha et separat nettverk fra resten av de ansatte, ettersom dette teamet trenger tilgang til den lokale serveren. De andre teamene trenger ikke tilgang til denne serveren og bør derfor være på et annet VLAN.

## VLAN 111 - Gjeste nett
Gjeste nettverket vil være isolert fra alle andre VLAN-er, og alle enheter på nettverket vil være isolert fra hverandre. Dette betyr at enheter på gjeste nettverket bare vil kunne kommunisere med ruteren. Gjester og alle personlige enheter som telefoner og smart klokker vil være på dette nettverket, ettersom disse ikke trenger lokal nettverks tilgang.