# Digikoppeling - Achtergrondinfo

Dit document bevat achtergrondkennis over de Digikoppeling-architectuur, beveiligingsstandaarden, en gedetailleerde protocol-beschrijvingen. Voor implementatievoorbeelden en de profielkeuze-beslisboom, zie [SKILL.md](SKILL.md).

## Architectuur

De Digikoppeling-architectuur is gebaseerd op een drielagenmodel dat inhoud, logistiek en transport van elkaar scheidt. Dit ontkoppelingsprincipe zorgt ervoor dat wijzigingen in de ene laag geen impact hebben op de andere lagen.

### Drielagenmodel

1. **Inhoud (Content/Payload)**: De daadwerkelijke bedrijfsgegevens die uitgewisseld worden. Dit is de verantwoordelijkheid van de applicaties en valt buiten de scope van Digikoppeling. Digikoppeling is payload-agnostisch: het maakt niet uit of het om XML, JSON, PDF of een ander formaat gaat.

2. **Logistiek (Envelope/Wrapper)**: De laag die zorgt voor de adressering, routering, beveiliging en betrouwbaarheid van het berichtenverkeer. Hier worden metadata toegevoegd zoals afzender-OIN, ontvanger-OIN, Message-ID, tijdstempel en beveiligingskenmerken. Dit is de kernlaag van Digikoppeling.

3. **Transport (Netwerk)**: De fysieke transportlaag die zorgt voor de daadwerkelijke verzending over het netwerk. Digikoppeling schrijft het gebruik van HTTPS (TLS) voor als transportprotocol. Communicatie verloopt typisch over Diginetwerk of het publieke internet.

### Componenten in de Keten

- **Applicatie**: De bedrijfsapplicatie die gegevens produceert of consumeert. Communiceert met de Digikoppeling-adapter via een interne interface.
- **API Gateway**: Optionele component voor het ontsluiten van REST-API's. Biedt functionaliteit als rate limiting, caching en API-management.
- **Message Broker / ESB**: Optionele intermediaire component voor berichtroutering, transformatie en orchestratie. Kan meerdere Digikoppeling-adapters aansturen.
- **Digikoppeling Adapter**: De kerncomponent die het Digikoppeling-protocol implementeert. Vertaalt interne berichten naar het juiste koppelvlakformaat (ebMS2, WUS, REST-API) en vice versa.
- **PKIoverheid Certificaten**: TLS-certificaten en optioneel signing/encryptie-certificaten uitgegeven onder de PKIoverheid-hiërarchie. Worden gebruikt voor authenticatie, integriteit en vertrouwelijkheid.
- **Service Contract**: De formele beschrijving van de dienst. Bij WUS is dit een WSDL, bij ebMS2 een CPA (Collaboration Protocol Agreement), bij REST-API een OpenAPI-specificatie.

### Ontkoppelingsprincipe

Het ontkoppelingsprincipe houdt in dat de drie lagen onafhankelijk van elkaar kunnen worden aangepast. Een organisatie kan bijvoorbeeld overstappen van ebMS2 naar REST-API (logistieke laag) zonder dat de bedrijfsapplicatie (inhoudelijke laag) of het netwerk (transportlaag) gewijzigd hoeft te worden. Dit maakt Digikoppeling toekomstbestendig en flexibel.

## Vier Koppelvlakstandaarden

Digikoppeling definieert vier koppelvlakstandaarden die elk een specifiek communicatiepatroon ondersteunen.

### REST-API

De REST-API koppelvlakstandaard is de nieuwste toevoeging aan Digikoppeling en biedt een moderne, lichtgewicht manier om gegevens uit te wisselen.

- **Communicatiepatroon**: Synchroon (request/response)
- **Basis**: Gebaseerd op de API Design Rules (ADR) van het Kennisplatform API's, zoals vastgesteld door het Forum Standaardisatie
- **Service Contract**: OpenAPI Specification (OAS) 3.x
- **Berichtformaat**: JSON (primair) of XML
- **HTTP-methoden**: GET (ophalen), POST (aanmaken), PUT (vervangen), PATCH (wijzigen), DELETE (verwijderen)
- **Adressering**: RESTful URL-structuur met OIN in het endpoint of header
- **Beveiliging**: TLS (transport), optioneel OAuth 2.0 voor autorisatie, PKIoverheid-certificaten voor authenticatie
- **FSC-integratie**: Het gebruik van Federated Service Connectivity (FSC) is verplicht bij Digikoppeling REST-API (vanaf v3.0.1). FSC verzorgt de federatieve autorisatie en logging van API-aanroepen tussen organisaties.

REST-API is geschikt voor synchrone bevragingen, CRUD-operaties en scenario's waar snelheid en eenvoud belangrijk zijn.

### WUS (SOAP)

WUS staat voor WSDL, UDDI en SOAP en biedt een gestandaardiseerde manier voor synchrone berichtuitwisseling op basis van webservices.

- **Communicatiepatroon**: Synchroon (request/response)
- **Service Contract**: WSDL (Web Services Description Language)
- **Berichtformaat**: SOAP XML (met SOAP envelope, header en body)
- **Profielen**:
  - **2W-be** (Messaging, Best-effort): Basis synchroon berichtverkeer zonder extra beveiliging op berichtniveau
  - **2W-be-S** (Messaging, Best-effort, Signed): Bericht wordt digitaal ondertekend met WS-Security en XML Digital Signature (XMLDSIG). Garandeert integriteit en onweerlegbaarheid.
  - **2W-be-SE** (Messaging, Best-effort, Signed & Encrypted): Bericht wordt ondertekend en versleuteld met WS-Security en XML Encryption. Garandeert integriteit, onweerlegbaarheid en vertrouwelijkheid.
- **Standaarden**: WS-Security 1.1, WS-Addressing, SOAP 1.1 (document-literal binding), MTOM voor binaire bijlagen
- **Adressering**: WS-Addressing headers met OIN-gebaseerde endpoint-URL's

WUS is geschikt voor synchrone transacties waarbij interoperabiliteit met bestaande SOAP-webservices vereist is.

### ebMS2

ebMS2 (Electronic Business Messaging Service version 2) biedt asynchrone, betrouwbare berichtuitwisseling op basis van de OASIS ebXML Messaging standaard.

- **Communicatiepatroon**: Asynchroon (Message-based, Message Queuing)
- **Service Contract**: CPA (Collaboration Protocol Agreement) - een XML-document dat door beide partijen wordt overeengekomen en de technische afspraken beschrijft
- **Berichtformaat**: SOAP 1.1 met ebMS2 headers, payload als MIME-attachment
- **Profielen**:
  - **osb-be** (Best-effort): Asynchroon berichtverkeer zonder betrouwbaarheidsgaranties
  - **osb-rm** (Reliable Messaging): Asynchroon berichtverkeer met MessageOrder, **once-and-only-once** (exactly-once) delivery, duplicate-eliminatie en Message Acknowledgements
  - **osb-be-S** (Best-effort, Signed): Asynchroon met ondertekening op berichtniveau
  - **osb-rm-S** (Reliable, Signed): Betrouwbaar asynchroon met ondertekening
  - **osb-be-E** (Best-effort, Encrypted): Asynchroon met versleuteling op berichtniveau
  - **osb-rm-E** (Reliable, Encrypted): Betrouwbaar asynchroon met versleuteling
- **Betrouwbaarheidsmechanismen** (rm-profielen):
  - **Once-and-only-once delivery** (exactly-once): Garandeert end-to-end dat een bericht precies één keer wordt afgeleverd, op basis van end-to-end retransmission
  - **Duplicate-eliminatie**: Herkent en verwijdert duplicaten op basis van MessageId
  - **Message Acknowledgements**: Ontvangstbevestigingen (Message Status Response)
  - **Message Ordering**: Optionele volgordelijkheid van berichten via ConversationId en SequenceNumber
  - **Retry-mechanisme**: Automatische herhaalpogingen bij falen, configureerbaar in de CPA

ebMS2 is geschikt voor scenario's waar betrouwbare, asynchrone aflevering essentieel is, zoals meldingen, mutaties en batchverwerking.

### Grote Berichten

De koppelvlakstandaard Grote Berichten biedt een oplossing voor het uitwisselen van berichten groter dan 20 MiB. Het gebruikt het claim-check patroon: het grote bestand wordt buiten de reguliere berichtenuitwisseling om overgedragen, terwijl een referentie (claim-check) via het normale kanaal wordt verstuurd.

- **Drempelwaarde**: Berichten groter dan 20 MiB moeten via Grote Berichten worden uitgewisseld
- **Patroon**: Claim-check (ook wel Attachment Deferral genoemd)
- **Protocol**: HTTP 1.1 met ondersteuning voor BYTE-RANGE (RFC 7233) voor hervatbare downloads

#### PULL-variant (ontvanger haalt op bij verzender)

1. Verzender plaatst het grote bestand op een beveiligde HTTP-server
2. Verzender stuurt een regulier Digikoppeling-bericht (via REST-API, WUS of ebMS2) met daarin de URL naar het bestand
3. Ontvanger ontvangt het bericht met de URL (de claim-check)
4. Ontvanger downloadt het bestand via HTTPS van de opgegeven URL
5. Bij onderbreking kan de download hervat worden dankzij BYTE-RANGE ondersteuning

#### PUSH-variant (verzender uploadt naar ontvanger)

1. Verzender stuurt een regulier Digikoppeling-bericht met metadata over het grote bestand
2. Ontvanger stelt een upload-endpoint beschikbaar
3. Verzender uploadt het bestand via HTTPS naar het endpoint van de ontvanger
4. Bij onderbreking kan de upload hervat worden dankzij BYTE-RANGE ondersteuning

#### POLL-variant (in consultatie, versie 3.9)

Versie 3.9 van de koppelvlakstandaard ligt sinds december 2026 als consultatieversie voor ([consultatieversie](https://logius-standaarden.github.io/Openbare-Consultaties/poll/Digikoppeling-Koppelvlakstandaard-GB/)). De vastgestelde versie blijft 3.8.1 met alleen PULL en PUSH. Versie 3.9 voegt een POLL-principe toe:

1. Ontvanger vraagt periodiek bij een POLL-service van de verzender (via een regulier Digikoppeling-koppelvlak) of er grote bestanden voor hem klaarstaan
2. Verzender antwoordt met de metadata van de klaarstaande bestanden, of zonder metadata als er niets klaarstaat
3. Ontvanger haalt het bestand op zoals bij de PULL-variant

- **GB021**: bestandsoverdracht bij POLL MOET voldoen aan dezelfde eisen als PULL
- **GB022**: verzender MOET het antwoord beperken tot bestanden voor het OIN dat bij authenticatie van het POLL-verzoek is vastgesteld
- **MD010**: bij poll bevat de metadata, net als bij pull, de `<senderUrl>`; POLL gebruikt het PULL-schema

#### Kenmerken

- **Hervatbaarheid**: HTTP 1.1 BYTE-RANGE ondersteuning maakt het mogelijk om onderbroken transfers te hervatten zonder opnieuw te beginnen
- **Beveiliging**: TLS voor transport, PKIoverheid-certificaten voor authenticatie, optioneel payload-encryptie
- **Combinatie**: Grote Berichten is altijd een aanvulling op een ander koppelvlak (REST-API, WUS of ebMS2) -- het reguliere bericht dat de claim-check bevat wordt via een van deze protocollen verstuurd
- **Geen maximum**: Er is geen bovengrens gedefinieerd voor de bestandsgrootte

## Beveiliging

Digikoppeling hanteert een meerlaags beveiligingsmodel dat zowel op transport- als op berichtniveau werkt.

### TLS-vereisten

TLS (Transport Layer Security) is verplicht voor alle Digikoppeling-communicatie. De volgende concrete voorschriften gelden:

| Regel | Voorschrift |
|-------|-------------|
| **TLS001** | Authenticatie is verplicht met TLS en PKIoverheid-certificaten. |
| **TLS002** | Tweezijdig TLS (two-way / mutual TLS) is verplicht voor alle vormen van berichtuitwisseling via Digikoppeling. |
| **TLS003** | De TLS-implementatie mag niet op SSL v3 en eerdere versies terugvallen; backward compatibility mode voor SSL v3 en eerder dient te worden uitgezet. |
| **TLS004** | Een serviceaanbieder is verplicht TLS 1.2 te ondersteunen; daarnaast is het aanbevolen om TLS 1.3 te ondersteunen. |
| **TLS005** | Voor communicatie over HTTPS is het verplicht poort 443 te gebruiken. |
| **TLS006** | Het is verplicht te voldoen aan de NCSC ICT-beveiligingsrichtlijnen voor TLS. |

De certificaat- en OIN-eisen vallen in dk/beveilig 3.0.0 onder de PKI-regels, niet onder de TLS-regels:

| Regel | Voorschrift |
|-------|-------------|
| **PKI001** | Het OIN van de organisatie moet opgenomen zijn in het `subject:serialNumber`-veld van het PKIoverheid-certificaat. |
| **PKI002** | Het certificaat moet geldig zijn (niet verlopen of ingetrokken); revocation checking is vereist. |
| **PKI005** | Certificaten moeten van het type PKIoverheid private root zijn (verplicht sinds 1-1-2021). |

### PKIoverheid Certificaten

Alle Digikoppeling-deelnemers moeten PKIoverheid-certificaten gebruiken voor authenticatie. Er zijn twee typen relevant:

- **TLS/SSL-certificaat**: Voor de transportbeveiliging (HTTPS). Verplicht voor alle koppelvlakken.
- **Ondertekening-/versleutelingscertificaat**: Voor berichtniveau-beveiliging (WS-Security, XMLDSIG). Vereist bij de signed en encrypted profielen.

### OIN-identificatie

Het Organisatie Identificatie Nummer (OIN) is de unieke identifier voor overheidsorganisaties binnen Digikoppeling:

- Elke deelnemende organisatie heeft een uniek OIN
- Het OIN wordt opgenomen in het PKIoverheid-certificaat (Subject.SerialNumber)
- Het OIN wordt gebruikt voor adressering en routering van berichten
- Het OIN-stelsel wordt beheerd door Logius
- Sub-OIN's zijn mogelijk voor organisatieonderdelen of specifieke systemen

### Berichtniveau-beveiliging

Naast transportbeveiliging (TLS) biedt Digikoppeling optioneel beveiliging op berichtniveau:

- **Ondertekening (Signing)**: Digitale handtekening op het bericht met behulp van XML Digital Signature (XMLDSIG). Algoritme: minimaal SHA-256 (SHA-1 is niet meer toegestaan). Garandeert integriteit en onweerlegbaarheid, ook wanneer het bericht via intermediairs (Message Broker, Message Gateway) wordt gerouteerd.
- **Versleuteling (Encryption)**: Versleuteling van de berichtinhoud met behulp van XML Encryption. Symmetrische versleuteling met AES-128 of AES-256 voor de payload, asymmetrische versleuteling (RSA) voor de sessiesleutel. Garandeert vertrouwelijkheid, ook bij opslag of doorgave via intermediairs.

Berichtniveau-beveiliging is essentieel wanneer er niet-vertrouwde intermediairs in de keten zitten, omdat TLS alleen de point-to-point verbinding beveiligt.

## Profielkeuze - Aanvullende Overwegingen

Naast de beslisboom in SKILL.md zijn er nog enkele overwegingen bij de profielkeuze:

- **Message Broker of Gateway in de keten**: Gebruik signed en/of encrypted profielen om end-to-end beveiliging te garanderen onafhankelijk van de intermediair.
- **Wettelijke onweerlegbaarheid vereist**: Gebruik een signed profiel zodat de afzender niet kan ontkennen het bericht te hebben verstuurd.
- **Gevoelige gegevens**: Gebruik een encrypted profiel om de vertrouwelijkheid van de payload te waarborgen, ook als het bericht wordt opgeslagen of gelogd.
- **Migratiepad**: Organisaties die van ebMS2/WUS naar REST-API willen migreren kunnen beide koppelvlakken parallel aanbieden gedurende een overgangsperiode.

## Handige Commando's

```bash
# Laatste wijzigingen architectuur
gh api repos/logius-standaarden/Digikoppeling-Architectuur/commits --jq '.[:5] | .[] | "\(.commit.committer.date) \(.commit.message | split("\n")[0])"'

# Alle Digikoppeling repos
gh api orgs/logius-standaarden/repos --paginate --jq '[.[] | select(.name | startswith("Digikoppeling"))] | sort_by(.name) | .[].name'

# Inhoud van een document
gh api repos/logius-standaarden/Digikoppeling-Architectuur/contents/1_dk_doel_document.md -H "Accept: application/vnd.github.raw"

# Open issues over alle DK repos
for repo in Digikoppeling-Architectuur Digikoppeling-Koppelvlakstandaard-REST-API Digikoppeling-Koppelvlakstandaard-ebMS2; do
  echo "=== $repo ===" && gh issue list --repo logius-standaarden/$repo
done

# OIN stelsel documentatie
gh api repos/logius-standaarden/OIN-Stelsel/contents --jq '.[].name'
```

## Gerelateerde Skills

| Skill | Relatie |
|-------|---------|
| `/ls-fsc` | FSC is verplicht bij Digikoppeling REST-API (v3.0.1+) |
| `/ls-iam` | OIN-Stelsel wordt gedeeld met IAM; OAuth/OIDC voor REST-API autorisatie |
| `/ls-api` | REST-API koppelvlak is gebaseerd op de API Design Rules |
| `/ls-pub` | ReSpec tooling voor Digikoppeling documentatie |
| `/ls` | Overzicht alle standaarden |
