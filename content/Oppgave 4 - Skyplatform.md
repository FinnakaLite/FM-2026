# Sammenligning: 
- Microsoft 365 / Azure
- Google Workspace
- AWS

### Fordeler og ulemper med MS 365 / Azure:

#### Fordeler:
En av de største fordelene ved å velge Azure er at det er en av de mest brukte sky løsningene i Norge, dermed er det enklere å koble det opp mot en client sin tenant. Når vi bruker Azure så er det enklere å koble server løsninger til apper sånn som Teams, OneDrive eller sharepoint. I tillegg blir det mye enklere å administrere siden man bruker samme bruker konto til å logge inn på Azure portalen som man bruker til alt annet Microsoft innenfor bedriften. 

Man får også alle brukerene i bedriften inn i Entra ID, en veldig kraftig 

#### Ulemper:
Azure er dyrt sammenlignet med andre skylevrandører. Hvis man skal hoste VM's er det ganske mye dyrere å gjøre dette med Azure sammenlignet med andre løsninger. I tilleg blir man lett avhengig til Microsoft sine løsningner, dette gjør det mue vanskeligere å bytte til en annen leverandør.

### Fordeler og ulemper med AWS:

#### Fordeler: 
Den største fordelene er at AWS har hundrevis av tjenester, og er den meste brukte sky tjenesteleverandøren globalt. Dette kan være en stor fordel når man samarbeider med klienter utenfor Norge. 

#### Ulemper:
Amazon tilbyr ikke en pakke som MS365 eller Google Workspace. På grunn av dette kan AWS være veldig vanskelig å bruke på egenhånd, men den kan fint kombineres med MS365 eller Google Workspace.

### Fordeler og Ulemper med Google Workspace:

#### Fordeler:
Google Workspace er hovedkonkurrenten til Microsoft 365. Mange syns at den har en mye enklere læringskurve enn Microsoft Programmene. Google Workspace kan også være mye billigere å bruke enn Microsoft 365. Google Workspace er 100% sky basert, dette betyr at det ikke går ann å lagre filer lokalt på maskinen. 

#### Ulemper:
Google Workspace pakken er mye enklere, dette betyr at man mister mange avanserte funksjoner som noen av avdelingen kan være avhengig av. I tillegg er Google Workspace nettbasert, det gjør det vanskeligere å jobbe offline. 


### Sikkerhetsanalyse av alle 3:
#### GDPR: 
Alle plattformene har et veldig høyt sikkerhets nivå. De opprettholder GDPR lovverket (hvis den er konfigurert på en forsvarlig måte.) Når det gjeller GDPR så må bedriften sikre at de har rutiner for sletting av gammel data, og sikre at de ikke deler sensitive filer. Du kan oppnå GDPR compliance med alle 3, men med MS365 er det mye enklere i praksis siden de har verktøy som Microsoft Purview. Purview lar compliance ansvarlig i bedriften få en god oversikt over hvor data ligger, og hvis det er data som kanskje ikke ligger på rett sted. Google Workspace og AWS har ikke like gode løsninger. 

#### MFA:
Både Google Workspace og MS365 har flere MFA løsninger å velge mellom, mens AWS har færre å velge mellom. I alt så er alle løsningene veldig sikre, men Google Workspace er bedre når det gjeller integrasjon av passkeys og andre nyere MFA teknologier. 

### Mulighet for skalering:
Ut av alle de 3 løsningene er MS365 den mest skalerbare. MS365 er laget for svært store bedrifter. Den er mye vanskeligere å bruke enn Google Workspace når bedriften er ganske liten, men når bedriften begynner å vokse er MS365 den eneste løsningen som tåler skaleringen på en god måte.

## Mitt valg:
Jeg velger å bruke MS365 / Azure. Jeg har flere grunner til dette:

#### 1. Nordlys er en Konsulentbedrift
Dette betyr at nordlys jobber tett sammen med andre bedrifter. Spørreundersøkelser viser at 85% av bedrifter i Norge med mer enn 10 ansatte bruker Microsoft 365. Dette betyr at de som er ansatt på de andre bedriftene bruker OneDrive, Teams, Sharepoint, og andre deler av MS365 Pakken. Når Nordlys velger å bruke MS365, gjør de livet sitt mye enklere når det gjeller kontakt med kundene. Kunden kan gi Nordlys tilgang til tennanten sin sånn at de kan dele filer mellom bedriftene. Hvis nordlys velger å bruke Google Workspace svikter de samarbeidsevnen sin.

#### 2. Tilgang til Entra ID
MS365 bruker entra ID som autentiseringsryggrad. Entra ID (tidligere Azure AD) er den kraftigste identitets løsningen som finnes på markedet. Og integreres veldig godt med andre produkter. Derfor trenger ansatte bare ett veldig kraftig passord i stedet for mange passord for alle de forskjellige løsningene bedriften bruker. Entra ID er LDAP-kompatibel og kan synkroniseres med lokale servere ved hjelp av Azure ARC eller Entra Connect. Dette betyr at vi kan integrere Entra ID i vårt lokale nettverk med RADIUS-autentisering som et eksempel.


# Plattformene som skal brukes:
## Sky Tjenester:
Nordlys skal bruke MS365 som sin hoved verktøyspakke. Følgene Microsoft tjenester skal bli brukt:

##### Teams:
Teams vil bli brukt til intern kommunikasjon og til kommunikasjon med kunder som også bruker Teams i sine leietakere. Teams vil også bli brukt til videomøter og interne kunngjøringer. En av de store fordelene med Teams er hvordan man kan lage grupper med folk. Man kan for eksempel opprette en gruppe for å kommunisere om et spesifikt prosjekt, dette bidrar til å holde informasjonen adskilt og gjør den enklere å finne.

##### OneDrive:
OneDrive vil bli brukt til å lagre nesten alle filene selskapet produserer. Alle tekstfiler, kontrakter og alle filer som skal leveres til klienten vil bli lagret i Onedrive. Innenfor Rådgivning-teamet vil ALLE filer være pålagt å lagres i Onedrive, slik at de ikke kan gå tapt. Onedrive gjør det veldig enkelt å dele filer som rapporter med eksterne. Onedrive integreres veldig bra med Teams, slik at du kan sende filer i gruppechatter og samtaler.

##### Exchange / Outlook:
MS365 vil også bli brukt til e-postsamtaler med klienter. Ved å bruke Outlook/Exchange gjør vi det veldig enkelt å bytte fra en Teams-samtale til en e-postsamtale, og vi sentraliserer alle dataene.

### Microsoft Pakke:
Når vi vurderer hvilken Microsoft pakke vi skal bruke for bedriften så anbefaler jeg Microsoft 365 Business Premium til alle ansatte. Dette inkulderer:
- 1TB av Skylagring per Ansatte
- Alle microsoft appene på desktop og på web
- Microsoft Defender
- Intune
- Entra ID
Den viktigeste delen her er at Buissness Premium inkulderer Entra ID og Intune. Buissness Standard inkluderer ikke dette. Entra ID gir oss mye bedre kontroll over tilganger og vi kan lett dele brukere inn i sikkerhetsgrupper. Vi får også tilgang til Intune som lar oss styre PCene til ansatte på en sikker måte, og vi kan innføre strenge regler for hva ansatte kan gjøre på PCen sin.

## Local Server:
### Specs:
Denne serveren skal være ganske kraftig, siden den skal erstatte 4 Workstation maskiner. Derfor skal den ha: 
1. 1-2 kraftige server CPUer med mange Threads for å håndtere mye data.
2. 32 TB med NVME SSD lagring til Aktiv Data (Data som håndteres)
3. 64 - 128 TB med HDD til arkivering av data. (Dette er data som ikke behandles aktivt av ansatte, men som bedriften fortsatt må ha tilgjenelig. Bedriften må etablere rutiner for sletting av gammel data som ikke trenges lenger.)
### Dataanalyse:
Jeg ønsker å forsatt ha en lokal server på kontoret til Dataanalyse teamet. Dataanalyse teamet jobber ofte med mange TB av data, som skal settes inn i store programmer som analysere datapunktene. Det blir unødvendig å gi alle ansatte på avdelingen sin egen Workstation maskin, derfor skal de bruke denne serveren til å utføre Dataanalyser. Dataen skal IKKE lagres på OneDrive på grunn av hvordan OneDrive hånterer veldig store filer, eller mapper med tusenvis av filer. Dataanalyse teamet skal bruke local serveren til å generere raporter som de deretter laster opp til onedrive, og kan dele med Rådgivnings teamet. 

### Andre VMer:
Serveren kan også brukes til å kjøre virtual machines. En av VMene som skal være aktiv på denne maskinen er en RADIUS server som kobles opp mot Entra ID. Dette skal brukes i nettverks oppsettet.
