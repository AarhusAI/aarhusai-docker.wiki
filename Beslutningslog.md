| Dato | Beslutning | Beslutningstager | Bemærkning |
| -- | -- | -- | -- |
| 24-04-2025 | Vi anvender open web ui brugergrænseflade til at understøtte alle roller | Udviklerteam + PO |
| 24-04-2025 | Vi udvider roller og rettigheder så de understøtter de behov vi har i kommunen. Dvs. at vi tilføjer en slutbruger og en local-admin rolle | Udviklerteam + PO | For at gøre dette er vi nødt til at lave vores egen fork af systemet, vi forsøger at levere vores ændringer tilbage til Open WebUI, hvis de vil have dem | |
| 12-05-2025 | Vi anvender "kimai" modellen til dataafgræsning hvor vi tager udgangspunkt i brugerens organisatoriske indplacering for at føje dem til grupper i open webui|teknisk PL | Nødvending beslutning for at forsætte arbejdet på projektet | 
| 03-06-2025 | Vi laver en fork, og patcher vores ændringer ind på core | PO + styregruppe | |
| 18-06-2025 | Permission til at fjerne muligheden for at tage et skærmbillede | | Patch, GDPR hensyn |
| 07-07-2025 | Rollenavne fra OIDC skal synliggøres i UI | Udviklingsteam | Patch |
| 07-07-2025 | *Forretningskrav*: Brugere skal automatisk tildeles rolle og grupper svarende til deres funktion i platformen og deres organisatoriske indplacering i Aarhus Kommune. *Muligheder*: Open WebUI understøtter kun "user" og "admin" roller. Der kan ikke tilføjes flere roller. Der kan oprettes et vilkårligt antal grupper. Rettigheder kan sættes individuelt for de grupper. Ligesom deling styres af grupper. Grupper og roller kan styres gennem claims i SSO. Det er delvist konfigurererbart, men ikke tilstrækkeligt til at det kan matche de organisatoriske data vi modtager ved login. *Beslutning*: Der laves et patch der laver mapping mellem de organisatoriske data som de udstilles i claims, og et det default format Open WebUI forstår. Automatisk gruppe og rolle mapping aktiveres i Open WebUI Der laves en særlig "builder" gruppe som bruger med den rolle sættes i  | - | Patch |
| 15-07-2025 | Hvis det er muligt skal patches wrappes i en kommentar der angiver at det er en patch of hvad det er, e.g. [WAS patch](https://github.com/itk-dev/open-webui/blob/b77f625d58df45d07f1d90b368abb4cbf326f7d8/src/routes/was/%2Bpage.svelte#L1) | Udviklingsteam | |
| 15-08-2025 | Logo er tilføjet til menu til venstre, godkendt pr. mail af core-teamet i et år | Udviklingsteam og PO | Patch |
| 15-08-2025 | `/was` redirekter til en url angivet i miljøvariable (skal henvise til en tilgængelighedserklæring på digitaliseringsstyrelsens hjemmeside) | Udviklingsteam og PO | Patch |
| 15-07-2025 | Bannere med information er, tilføjet til chatsiden, så de er synlige hele tiden for at muliggøre at nogle informationer er tilgængelige hele tiden. | Udviklingsteam og PO | Patch |
| 19-08-2025 | Alle slutbrugere skal anmode om godkendelse i systemregisteret og herefter godkendes automatisk | Styregruppe | Det kan give performanceudfordringer hvis mange medarbejdere logger på på en gang |
| 20-08-2025 | I UIen skal der informeres om system-register-anmoding når brugere logger ind | Udviklingsteam og PO | Patch |
| 27-08-2025 | Det tager ekstrem lang til med filupload, vi anvender derfor en VLLM til at behandle filen hurtigere |Brugere, PO og udviklerteam|VLLM server|
| 30-9-2025 | Anmodninger om builder roller skal sendes til respektive digitaliseringschefer | DSG - styregruppe ||
| 6-10-2025 | Ny patch til kildeangivelse på viden | PO | Patch der ikke kræver meget vedligehold |
| 31-10-2025 | Ny søgning nødvendig. Da vores anvendere oplevede at søgemanskinen primært søgte efter indhold på engelsk og ikke fandt de ønskede resultater. Vi har indsat en søge-server der søger bredt, og som vi selv kan lave skabelonder til | PO og udviklerteam ||
