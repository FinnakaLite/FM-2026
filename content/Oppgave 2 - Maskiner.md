# Maskin pakker:
## Pakke 1 - Super Budget - 4984 KR:

PC: HP Laptop 14-ep0807no i3-N305/8/128 14" **3495 KR**
- 14 Tommers Skjerm
- Intel i3 Processor
- 8GB ram
- 128GB SSD
- Windows 11 

Skjerm: Lenovo L27-41 27/FHD/IPS/100Hz/4ms/250 27" skjerm **1190 KR**
- 27 Tommers
- 100 Hz
- IPS Panel

Tastatur og Mus: Logik sett m/ trådløs tastatur og mus **299 KR**

Ingen Hodetelefoner. Ingen Dokking Stasjon

## Pakke 2 - Medium Pakken - 16922 KR:

PC: HP OmniBook X Flip AI 7-350/32/512/OLED 14" **9995 KR**
- 14 Tommers Skjerm
- Ryzen 7 CPU
- OLED Skjerm
- 32 GB Ram
- 512 GB SSD
- Windows 11
- Touch Screen

Skjerm: 2x  LG UltraGear 27G411 27'' FHD/IPS/144Hz/1ms gaming-skjerm **2580 KR**
- 27 Tommers
- 144 HZ
- IPS Panel
- Display Port

Tastatur og Mus: Logitech MK345 trådløst tastatur og mus **449 KR**
- Bedre kvalitet
- Logitech Branded

Hodetelefoner: Logitech Zone Vibe 100 trådløst headset (grafitt) **1299 KR**
- God Padding
- God kvalitet

Docking Stasjon: HP USB-C/A Universal G2 dockingstasjon **2599**
- Enkel passthrough til skjermene
- Virker med de fleste pcene
- Har Ethernet
- Har 2x Display Port

# Sammenligning:
## Fordeler og Ulemper:
### Fordeler med Pakke 1:
Den eneste fordelen med å velge pakke 1 er at den er 1/3 av prisen til Pakke 2. Pakke 1 kan være aktuelt for en ansatt som jobber kun med noen dokumenter en gang i blant.

### Ulemper med Pakke 1:
1. PCen må byttes ut veldig fort, det tar bare noen tabs I google chrome før pcen så vidt virker
2. Veldig lite batteri
Det er MANGE flere ulemper med pakke 1. Det kan sies at pakke 1 er rett og slett e-avfall, siden den kommer til å bli nesten ubrukelig innen et år. 8GB med ram er ikke nok i 2026. Selv om man sparer MYE penger ved å velge pakke 1, kommer man til å bruke mer resurser på denne maskinen. Siden alt skjer så sakte kommer det til å koste bedriften mer i lønn enn det ville koste å kjøpe inn en ny PC.

### Fordeler med Pakke 2:
1. 32 GB med ram gir PCen superkrefter sammenlignet med pakke 1
2. De får 2 skjermer isteden for 1 extern skjerm. Mange ansatte foretrekker dette
3. Mye bedre tastatur og mus
4. Klarer å ha samtaler uten at hele kontoret hører det
5. Ganske kraftig processor
6. Docking stasjon som gjør til at ALT kommer over en kabel. Dette gjør pulten mer ryddig og betyr at man ikke må koble seg til skjermene manuelt.

### Ulemper med Pakke 2: 
Den største ulempen med pakke 2 er kostnadene. Det kan være vanskelig å få sjefen i firmaet til å godkjenne den dyrere pakken, siden på papir er en 3x prisforkjell mye større, selv om det kommer til å koste mindre langsiktig. 

## Valg:
Jeg velger **Pakke 2** til ALLE ansatte. Dette er fordi det kan være en veldig god ide å ha fast satte pakker siden det reduserer kostnader for bedriften. Hvis alle i bedriften har samme utstyr, selv om dette betyr at noen ansatte kommer til å få en unødvendig kraftig maskin, reduserer det prisene overalt fordi bedriften kan kjøpe inn mange om gangen til en rabattert pris.

Når alle har samme system blir det mye enklere for IT hjelpen å fixse problemer som ansatte har. Og hvis det er et fysisk problem, så kan bedriften ha noen pcer liggende til å erstatte den. 

Kort oppsummert blir det mye bedre for bedriften på lang sikt å velge pakke 2 siden de kan kjøpe mye på en gang og ha det på et lokalt lager.


# Vedlikehold og håndtering av feil:
## Oppsett av PCen:
Når en ny ansatt begynner ved firmaet, skal de få en pc fra pakke 2. Denne pcen skal legges inn i Intune sånn at den kan fjernstyres av bedriften. Alt som den ansatte trenger blir lastet ned automatisk av intune, inkludert RADIUS certifikatene til internet tilgang. Deretter logger de bare inn med sin Entra ID.

## Monitoring og logging:

### Microsoft Defender:
Siden alle ansatte skal få MS365 Buissness Premium pakken, får vi tilgang til Intune Plan 1, dette inkluderer en integrasjon med Windows Defender. IT ansvarlig får informasjon om hendelser inne på sin Intune dashboard, og kan sette opp policies for å håndtere situasjonen automatisk. Les mer om dette her: [Integrate Microsoft Defender for Endpoint with Intune for Device Compliance - Microsoft Intune | Microsoft Learn](https://learn.microsoft.com/en-us/intune/intune-service/protect/microsoft-defender-with-intune)

### Intune Monitoring:
Med Intune kan vi se mye informasjon om hva som skjer på PCen, for eksempel så kan vi se hvis pcen ofte går tom for resurser.