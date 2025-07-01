Eslint.js
Linter installeren.
Linter was al geïnstalleerd alleen ik wilde het nu ook toepassen op me java script dus ik ging
kijken of dat werkt.
ik voerde ‘’npx eslint .
’’ uit en deze gaf een error
ik heb moest toen het pakket Globals uitvoeren om deze te laten werken.
1
Nadat te hebben geïnstalleerd deed ik weer npx eslin en toen kreeg ik deze error
Aangezien ik een fork had aangemaakt moest ik even een nieuwe .env inloggen toen deed
alles het weer.
Toen kwam deze error. toen dit nog een keer gedaan: npm install eslint --save-dev
Ik heb toen aan chat gevraagd wat kan ik nu doen en toen kwam hij uit bij een nieuwe
eslint.config.mjs
hierdoor geeft hij geen undefined error aan aangezien die er wel is in de
omdat ik een externe bibliotheek zoals Swiper voor sliders of List voor lijstmanipulatie
gebruik, maar je importeert deze misschien niet op de traditionele manier (bijvoorbeeld via
een script-tag in je HTML).
Door ze als volgt in je ESLint-config te zetten:
globals: {
Swiper: "readonly"
,
List: "readonly"
,
error: "readonly"
}
vertel je ESLint: "Deze variabelen bestaan wel, maar verander ze niet.
" Dit voorkomt fouten
dat deze variabelen niet gedefinieerd zijn, terwijl je er zeker van bent dat ze in de runtime
aanwezig zijn. dus als ik ze ga checken krijg ik hierdoor geen error . zoals hier onder dus als
je hem in de readonly zet geeft hij geen error
Nu als ik npx eslint . doe dan krijg ik geen errors meer. door readonly denk het systeem niet
meer dat het ongedefinieerd is.
Validator.js
Ik heb gekozen om ook validator te installeren op onze server.js aangezien er eers wel een
validator was op onze server alleen die stond blijkbaar op onze browser met het stukje code:
`<input name="email" type="email" required>`
Ik ben toch op gaan zoeken of dit inderdaad bedoeld is voor een browser validator en dat
klopt inderdaad.
Met behulp van: https://www.npmjs.com/package/validatorjs?activeT ab=readme
Toen ik eenmaal NPM install validator.js had gedaan kreeg ik het volgende te zien in mijn
terminal:
Ik kreeg 3 vulnerabilities 1low en 2 moderate
De validator is is wel succesvol geinstalleerd. Ik heb uit eindelijk npm audit fix en npm audit
geprobeerd en dit gebeurde er toen.
Ik heb toen chat gpt gevraagd of hij mij zou willen uitleggen wat deze erros dan betekenen
en wat voor invloed deze zou moeten hebben.
Wat betekent die error volgens chat gpt
NPM geeft 3 meldingen over kwetsbaarheden (vulnerabilities):
1. Server-Side Request Forgery (SSRF) in de package request
2. Prototype Pollution en andere issues in tough-cookie
"No fix available"
Betekent dat deze kwetsbaarheid in een gebruikte package zit waarvoor nog geen update
beschikbaar is. Vaak zit dit in packages die indirect via andere modules zijn meegekomen.
Wat kan ik hier aan doen?
Niks doen (veilig zolang je geen onbetrouwbare input via request verwerkt of naar
onbekende externe URL’s pusht).
Beperk risico door niet te vertrouwen op user input of door packages zoals request te
vermijden als je die niet nodig hebt.
Ik kan daavoor npm fix audit/ npm audit uitvoeren. Alleen het blijkt dat het niet veel inpact
heeft. En ik wil het namelijk niet forceren.
Nadat ik deze code van de website validator.js heb kunnen combineren op mijn visual code.
Kreeg ik dit:
Dit betekent dat de validatie uit de browser wordt gebruikt en niet vanuit de validator.js nu
vraag me af waarom hij mijn validator niet gebruikt. Dit komt waarschijnlijk omdat ik required
heb aan staan in mijn HTML.
Hij deed het! tot dat ik NPM Start intikte en toen node server.js ging draaien in de terminal,
deed hij niks meer… Ik begreep er niks van… Ik ben toen 2 dagen bezig geweest om dit te
fixen maar het lukte niet. Ik ben toen opnieuw begonnen met de HTML code die ik al had.
Ik heb Chat gpt gevraagd of hij wist wat er fout was, en hij zei dat er geen conectie was met
de server. Uiteindelijk ben ik met een nieuwe Javascript en Server.js code aan de slag
gegaan met behulp van Chat GPT. Zie hieronder de uitleg hoe het werkt.
Nu ik de validator had geïnstalleerd had was ik nu heel erg zoekende wat moet ik nu doen
en hoe kom ik nu verder.
Deze pagina is eigenlijk opgedeeld in een
formulier om een account aan te maken:
Ik zal even stap voor stap erdoorheen gaan
wat er waarom deze dingen belangrijk zijn:
kijk de formData, en de Erros en succes
messages komen vanuit de server, dit is
veiliger dan dat je het doet vanuit de
webbrowser
Formdata= laat je de naam tonen die je al
eerder hebt ingevuld. Dat herkent de server.
Errors, in dit geval per filter: toont de
foutmeldingen per veld.
succes message zegt het al toont een
succesbericht.
Deze POST is de gevens worden gestuurd
naar de server /add-account, de enctype is
nodig om bestanden zoals een foto te kunnen
uploaden.
Voor de rest heb je per veld een HTML waar
een paar vereisten bij zijn zoals een
maximum aantal woorden/ tekens en
hoofdletters.
Ook zit er Javascript bij om aan te geven welke tekens er wel en niet in mogen etc.
Ik had eerst de Javascript code in de Server.JS gezet dat was een beetje een suffe fout van
mij aangezien dit niet heel netjes is. Nu heb ik Validator.JS map aangemaakt en daar als me
Java ingezet. Nu staat het opgeruimd en netjes
in mijn Validator mapje.
Mijn Javascript code geeft eigenlijk aan dat er bepaalde dingen wel en niet mogen.
Dit is namelijk super handig want het moeten bijvoorbeeld punten of hoofdletters worden
gebruikt. Wat mag er wel en hoeveel krakaters minimaal.
Ook voor het password zijn er strenge regels. Grootte van een afbeelding alleen: JPg, JEpg
en PNG
Ook is er een hoofd validatie die checkt of het hele formulier en roept dan een array als er
een foutmelding is en stuurt deze dan terug naar gebruiker. Zie hieronder enkele
voorbeelden.
De frontend zorgt voor het formulier waar de gebruiker zijn naam, email en wachtwoord
invult. Dit formulier stuurt via een POST-verzoek de gegevens naar de backend, waar mijn
server.js alles controleert met een validator, de gegevens opslaat in MongoDB, en
uiteindelijk de gebruiker inlogt en doorstuurt naar zijn profiel.
"
Drag and drop
Ik ben inmiddels begonnen met mijn drag and drop en dan met name een toevoeging dat ik
Eerst wilde ik een drag and drop implementeren zodat de opgeslagen artiesten naar een
prullenbak konden slepen en dat deze werd verwijderd uit de database dus ook uit je
opgeslagen artiest, met overleg heb ik met Ivo besproken dat de uitdaging voor nu te groot
was. Dus heb ik ervoor gekozen om de opgeslagen artiesten door middel van een drag and
drop te kunnen verplaatsen van volgorde in plaats van de al geplaatste buttons die ook
kunnen filteren.
Wat heb ik als eerst gedaan, eerst heb ik de html geschreven en waar zo nodig aangepast
zodat ik deze kon linken met mijn java script.
Zoals je hier kunt zien is er
wel wat veranderd in de
code vergeleken met de
vorige code, ik zal even het
verschil uitleggen.
De oude code hieronder zie je wat er bij de nieuwe code verandert is:
Ul is de class list, wat nu
standaard is aangezien je
hiermee de class kunt
bewerken. Wat heb ik nu
gedaan bij de nieuwe code?:
Ik heb een ID toegevoegd
aan de <ul> zodat ik in
JavaScript precies deze lijst
kan selecteren. Daarmee
weet het script waar de
artiesten staan om ze te
sorteren of te herschikken.
De it heet draggable-list aangezien we een drag and drop zullen gaan toevoegen.
Nu heb ik hier javasript aan toegegoegd om de drag and drop te laten functioneren.
en die ziet er als volgt uit.
Deze code is wat complexer maar ik zal hem uitleggen!
In de oude code wordt het gesleepte item eerst uit de lijst
verwijderd. Daarna wordt er op de nieuwe plek een HTML-kopie
van dat item toegevoegd. Omdat dit een volledig nieuw element is
in de pagina, moeten alle functies voor slepen en loslaten
opnieuw worden gekoppeld aan dit nieuwe element. Dit maakt de
code ingewikkelder en minder efficiënt. Bovendien is deze aanpak
gevoeliger voor fouten, vooral als er veel items of extra
functionaliteit zijn.
In de nieuwe code gebeurt er hetzelfde alleen is de code
simpeler en fijner te gebruiken, de zogeheten Vanilla JS
In de nieuwe code wordt het daadwerkelijke item dat je sleept
verplaatst naar een andere plek in de lijst. Er wordt dus geen
kopie van het item gemaakt. Omdat het nog steeds hetzelfde
element is, blijven alle functies voor slepen en loslaten vanzelf
werken. De code kijkt ook naar de positie waar je het item loslaat:
als je het meer aan de bovenkant van een ander item loslaat,
wordt het erboven geplaatst; als je het aan de onderkant loslaat,
komt het eronder. Zodra het item is verplaatst, wordt de
nieuwe volgorde automatisch naar de server gestuurd
zodat die wordt opgeslagen.
Waarom Vanilla JS?
Omdat je binnen de webpagina elementen kunt slepen
in plaats van een Library te downloaden.
De code gebruikt alleen standaard Vanilla JavaScript
zonder extra libraries. Dat is handig, want het maakt de
site sneller en je houdt volledige controle over de
werking van het slepen.
Ook heb ik hier wat CSS aan toegevoegd om iets meer
effect te geven. Om de gebruiker een nog betere
ervaring te geven.
Ik heb ervoor gekozen als je de opgeslagen artiesten
sleept dat er een gekleurd randje ontstaat!
Ik zal de code wat breter uitleggen! Hieronder.
CSS
Het eerste wat je ziet is de draggable-list, de
container waarin de sleepbare items zich
bevinden. Ik heb de direction en gap
aangepast; verder spreekt dat voor zich.
Dit stukje CSS is voor de items in de lijst die je
individueel kunt slepen. De background zorgt
voor de lichtgrijze achtergrond achter de items.
De border is uiteraard de rand, die ook
lichtgrijs is. Border-radius zorgt voor afgeronde
hoeken. Cursor: grab; geeft het handicoontje
weer, zodat je weet dat je het item kunt
oppakken. Transition zorgt voor de animatie
wanneer je over het item hovert of het sleept.
Grid item is interessant omdat het een donkere
achtergrond krijgt tijdens het slepen, waardoor
er meer diepte ontstaat.
Ik heb CSS toegepast op het item dat je
daadwerkelijk sleept.
Opacity zorgt ervoor dat het item wat doorzichtiger wordt wanneer je het oppakt en sleept.
Transform vergroot het item een beetje zodra je het oppakt, zodat er meer onderscheid is.
Daarnaast heb ik een donkerrode rand toegevoegd, zodat je duidelijk ziet welk item je aan
het slepen bent. De z-index zorgt ervoor dat het item zich voor de andere elementen toont,
zodat je goed kunt zien wat je sleept.
Eslint.js 2.0
Aangezien er in de periode veel is gebeurd op de server dat ik is, ga ik even checken of mijn
Eslint nog werkt en dit gebeurde er.
Aangezien in de Validator.js library had gedownload was er natuurlijk een error. Het is is
goed dat ik dit nog even doe en dubbel check want nu moet ik mij. ESlint code aanpassen.
Toen deed ik weer NPX Eslint en was er 1 error weg maar die andere bleef wel staan:
Ik ben dit vergeten onderaan mijn validator.js code te zetten:
Hierdoor kon hij de pagina niet zien. Nu kunnen andere
bestanden validator importeren en gebruiken. Toen kreeg ik
wel weer een error en toen ben ik gaan google om mijn eslint wel uit te schakelen.
Dit was in principe heel simpel aan te passen: Ik heb het volgende gedaan in me
eslint.config.mjs bestand.
Zoals je ziet is het laatste stukje aangepast omdat hij de vars niet zag en ik heb gezegd dat
hij de variable van de validator moest negeren. Het is niet de beste optie. Je kunt als het
goed is ook in de java bepaalde dingen aanpassen, maar het is niet perse slecht.
De eslint geeft iedergeval geen errors meer aan.