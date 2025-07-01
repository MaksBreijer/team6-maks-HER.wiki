# Herkansing Wiki Maks Breijer

## 1. Prototyping

### Orienteren en Begrijpen

## 2. Vakkundig ontwerpen 

### Linter installeren.

De linter was al geïnstalleerd, maar ik wilde deze nu specifiek toepassen op mijn JavaScript-bestanden om te controleren of alles goed werkte en of ik de juiste configuratie had. Daarom besloot ik te testen of de linter ook effectief mijn JavaScript-code zou controleren en eventuele fouten of inconsistenties zou opsporen.

ik voerde ‘’npx eslint .’’ uit en deze gaf een error
ik heb moest toen het pakket Globals uitvoeren om deze te laten werken. 

<img width="300" alt="Scherm­afbeelding 2025-04-07 om 17 25 14" src="https://github.com/user-attachments/assets/d086f4a5-2078-4319-b03c-82df5adafae1" />


Nadat te hebben geïnstalleerd deed ik weer npx eslin en toen kreeg ik deze error

<img width="500" alt="Scherm­afbeelding 2025-04-07 om 17 25 39" src="https://github.com/user-attachments/assets/b327bae3-1703-43b0-9d6b-80241052cb61" />


Aangezien ik een fork had aangemaakt moest ik even een nieuwe .env inloggen toen deed alles het weer.

<img width="600" alt="Scherm­afbeelding 2025-04-07 om 17 26 19" src="https://github.com/user-attachments/assets/ad18f0b5-77f9-4fb0-b526-7b8a90579758" />

Toen kwam deze error. toen dit nog een keer gedaan: npm install eslint --save-dev

Ik heb toen aan chat gevraagd wat kan ik nu doen en toen kwam hij uit bij een nieuwe eslint.config.mjs
 
<img width="531" alt="Scherm­afbeelding 2025-04-07 om 17 26 53" src="https://github.com/user-attachments/assets/b3623534-321f-4df1-abbe-1b85dcd71a20" />

hierdoor geeft hij geen undefined error aan aangezien die er wel is in de 

omdat ik een externe bibliotheek zoals Swiper voor sliders of List voor lijstmanipulatie gebruik, maar je importeert deze misschien niet op de traditionele manier (bijvoorbeeld via een script-tag in je HTML).
 Door ze als volgt in je ESLint-config te zetten:
  
<img width="207" alt="Scherm­afbeelding 2025-04-07 om 17 29 11" src="https://github.com/user-attachments/assets/f1721b80-c075-4606-af43-8d8840220b8a" />


vertel je ESLint: "Deze variabelen bestaan wel, maar verander ze niet." Dit voorkomt fouten dat deze variabelen niet gedefinieerd zijn, terwijl je er zeker van bent dat ze in de runtime aanwezig zijn. dus als ik ze ga checken krijg ik hierdoor geen error . zoals hier onder dus als je hem in de readonly zet geeft hij geen error

<img width="500" alt="Scherm­afbeelding 2025-04-07 om 17 27 21" src="https://github.com/user-attachments/assets/09a30f28-751c-48ce-9db9-a84dde3921ba" />

Eerst ben ik de website van https://eslint.org/docs/latest/use/getting-started (via DLO) gaan raadplegen om te begrijpen hoe je een linter installeert en hoe je ermee werkt. Nadat ik meerdere keren de NPX-opdrachten had gecontroleerd en tegen verschillende errors aanliep, werkte ik samen met ChatGPT om de oorzaken van de fouten te achterhalen. Uiteindelijk ontdekte ik dat de fouten veroorzaakt werden doordat bepaalde variabelen niet als gedefinieerd werden herkend. Door de oplossing met "readonly" toe te passen, zorgde ik ervoor dat het systeem deze variabelen niet meer als ongedefinieerd beschouwde, waardoor de errors verdwenen.

<img width="500" alt="Screenshot 2025-06-18 at 21 44 06" src="https://github.com/user-attachments/assets/3fe79ff2-50a4-4be7-b256-81646b0cc8d8" />

