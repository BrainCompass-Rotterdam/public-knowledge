# BrainCompass — Platform & technologie

## Talentinzichten in jouw werkomgeving

BrainCompass levert een cloudgebaseerd Talent Potential Platform voor assessments, contextgerichte Compassen en talentontwikkeling. De software is als SaaS beschikbaar: deelnemers en bevoegde professionals gebruiken het platform via hun browser, zonder een eigen BrainCompass-installatie te hoeven beheren.

Onze technologie maakt inzicht in mensen bruikbaar bij selectie, onboarding, ontwikkeling en samenwerking. Je kunt starten met één toepassing en, waar passend en toegestaan, voortbouwen op eerder verkregen inzichten.

## Architectuur op hoofdlijnen

```mermaid
flowchart TD
    A["Deelnemers, HR, leidinggevenden en Navigators"] --> B["BrainCompass webplatform"]
    B --> C["Assessment en context"]
    C --> D["BrainCompass-meet- en interpretatiekader"]
    D --> E["Compassen en rapportages"]
    E --> F["Bevoegde gebruikers"]
    I["Integraties: Workforce, ATS, Embedded en Ask"] <--> B
    B --- G["Cloudinfrastructuur en gegevensbeheer"]
```

Dit is een functioneel overzicht, geen netwerktopologie of beschrijving van alle gegevensstromen. De concrete afname, rapportage, integratie en toegang hangen af van de gekozen toepassing.

Het platform heeft een webinterface, applicatielaag, API's en gegevensopslag. De applicatie wordt containergebaseerd beheerd. Productie en acceptatie hebben afzonderlijke omgevingen, waarmee wijzigingen gecontroleerd kunnen worden voorbereid.

## Hosting en gegevensbeheer

Het BrainCompass-platform wordt gehost bij DigitalOcean, met een beheerde productiedatabase in Amsterdam, Nederland.

BrainCompass beheert de applicatie en de inrichting van de dienstverlening. Cloud- en andere dienstverleners ondersteunen specifieke onderdelen. Bij een klantimplementatie stemmen we relevante gegevensuitwisseling, toegangsrechten, leveranciersvoorwaarden en eventuele aanvullende hosting- of locatie-eisen af.

## Informatiebeveiliging en continuïteit

Het informatiebeveiligingsmanagementsysteem van BrainCompass B.V. is gecertificeerd volgens ISO/IEC 27001:2022 door ProCertify (certificaat 27001 06122026.1).

Onze aanpak omvat beveiligde verbindingen, authenticatie en rolgebaseerde toegang, gecontroleerd wijzigingsbeheer, monitoring en voorzieningen voor back-up en herstel. Deze onderwerpen worden beheerd binnen het informatiebeveiligingsmanagementsysteem.

Voor specifieke eisen aan beschikbaarheid, herstel, hosting of gegevensbescherming bespreken we de passende afspraken met de klant. De certificering betreft het managementsysteem binnen het gecertificeerde toepassingsgebied en is geen afzonderlijke productcertificering of beschikbaarheidsgarantie.

## AI: van inzicht naar begrijpelijke toepassing

BrainCompass onderscheidt drie functies in zijn productarchitectuur:

1. **Meting:** assessmentinstrumenten brengen relevante drijfveren in kaart.
2. **Interpretatie:** het eigen BrainCompass-kader verbindt deze informatie met relevante rol- en organisatiecontext, waar toepasselijk aangevuld met andere informatie.
3. **Terugkoppeling en ontsluiting:** rapportages en, waar ingezet, generatieve AI helpen inzichten begrijpelijk en bruikbaar te maken voor de betreffende gebruiker.

Het uitgangspunt is dat AI het menselijk oordeel ondersteunt, geen zelfstandige nieuwe assessmentscores of selectiecriteria vaststelt en geen autonome personeelsbeslissingen neemt. De gebruiker beoordeelt de uitkomsten en bepaalt de vervolgstap.

De benodigde informatie en voorwaarden voor AI-verwerking worden per toepassing beoordeeld. BrainCompass hanteert dataminimalisatie en doelbinding als uitgangspunten.

## Integraties

BrainCompass sluit aan op bestaande werkprocessen via vier integratietypen:

- **Workforce:** medewerkersgegevens verbinden met BrainCompass, bijvoorbeeld via Nmbrs.
- **ATS:** assessments inzetten binnen het recruitmentproces, bijvoorbeeld via Tellent Recruitee.
- **Embedded:** assessmentfunctionaliteit opnemen in het eigen digitale product via de API.
- **BrainCompass Ask:** vanuit de eigen AI-assistent vragen stellen over toegestane BrainCompass-inzichten via MCP, met behoud van bestaande persoonlijke inzagerechten.

De aansluiting, gegevensuitwisseling en toegang worden per implementatie afgestemd. BrainCompass is geen vervanging van het HR- of recruitmentsysteem, maar maakt talentinzichten bruikbaar binnen die omgeving.

## Inkoop en technische beoordeling

Wil je BrainCompass beoordelen als leverancier of onderzoeken hoe het platform aansluit op jouw IT-landschap? We bespreken graag de relevante technische, privacy- en securityvragen. Aanvullende architectuurinformatie, de formele Verklaring van Toepasselijkheid en contractuele afspraken zijn waar passend op aanvraag beschikbaar.

Contact: support@braincompass.com · https://www.braincompass.com
