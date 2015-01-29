_Name: Jelles Wester;_
_Student-number: 10004531 (new) & 6303307 (old)_
_Course: Programming project_
_Date: 29-1-2015_

## Process Book: Breinbreker

### Kort samengevat:
De breinbreker applicatie is een spelletje dat enigszins lijkt op het Sudoku spel. Het is een bestaand spel, maar tot op heden is er nog geen android applicatie van verschenen op de markt. Het spel is te zien in de onderstaande afbeelding. Het doel van het spel is om de som op te lossen. Iedere letter staat voor een cijfer en de speler moet zien te achterhalen, welke letter voor welk cijfer staat. De letters zijn wel consistent, wat betekent dat bijvoorbeeld de letter G overal voor hetzelfde cijfer staat.

![](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/Breinbreker.png)

### Hoe ziet deze app eruit? 
Hieronder volgen alle activities en hun screenshots die de app bevat.

##### StartScreenActivity:

![StartScreenActivity](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/Screenshot_2015-01-29-12-06-05.png)

In het beginscherm (StartScreenActivity) bevinden zich drie knoppen: 'Continue Game', 'New Game' en 'High Score'. De 'Continue Game' knop zal alleen verschijnen wanneer de gebruiker een spel open heeft laten staan, zodat hij het spel verder kan spelen. Logischerwijs leiden de 'Continue Game' en 'New Game' knoppen naar de GamePlayActivity en de 'High Score' knop naar de HighScoreActivity.

##### GamePlayActivity:

![GamePlayActivity](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/Screenshot_2015-01-29-12-06-14.png)

In het spelscherm (GamePlayActivity) bevinden zich het spelbord, een teller en twee knoppen: 'Back' en 'Hint'. Het Spelbord is gemaakt met behulp van een TableView. De scrollers waarmee de gebruiker het juiste nummer kan zoeken zijn gemaakt met behulp van NumberPickers. Er zijn negen LinearLayouts gebruikt, met elk daarin 4 TextViews en 4 NumberPickers om alles op zijn plaats te houden. Op het moment dat er een spel wordt gestart en er op een bepaalde plek een letterreeks komt te staan die korter is dan vier, worden de onnodige NumberPickers uitgezet en daardoor onbruikbaar gemaakt. Daarnaast scrollen de NumberPickers synchroon. Dat wil zeggen dat als de gebruiker een NumberPicker onder bijvoorbeeld de letter 'A' scrollt, dan zullen de andere NumberPickers onder een letter 'A' mee bewegen.

De teller is geïmplementeerd met behulp van een Chronometer. De 'Back' knop leidt de gebruiker terug naar het beginscherm en de 'Hint' knop geeft de gebruiker een willekeurige letter cadeau. De bijbehorende NumberPickers zullen dus veranderen naar het antwoord en worden vervolgens uitgezet, zodat de gebruiker ze niet meer kan aanpassen. Per hint krijgt de gebruiker echter wel een tijdstraf. Deze straf zal met behulp van een Toast laten zien worden aan de gebruiker en daarbij zal de tijd toegevoegd worden aan de teller. De gebruiker kan maximaal 5 hints vragen.

##### YouWonActivity:

![YouWonActivity](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/Screenshot_2015-01-29-12-09-42.png)

In het win scherm (YouWonActivity) bevinden zich twee knoppen: 'Back' en 'Save'. Daarbij wordt de tijdscore van het afgelopen spel laten zien en wordt de gebruiker om zijn naam gevraagd. De 'Save' knop en het vragen naar de naam van de gebruiker gebeurt echter alleen als de tijdscore hoog genoeg is om in de highscore te komen. De reden waarom er niet al direct een toetsenbord in het scherm komt als de tijdscore hoog genoeg is, komt doordat de gebruiker er ook voor kan kiezen om geen naam in te vullen. Hij kan ook met behulp van de 'Back' knop gelijk terug naar het beginscherm gaan. Als de gebruiker zijn naam heeft ingevuld en op de 'Save' knop heeft gedrukt, opent zich het highscore scherm. Als de gebruiker geen naam invult, maar wel op de 'Save' knop drukt zal hem gevraagd worden dit wel te doen.

##### HighScoreActivity:

![HighScoreActivity Local](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/Screenshot_2015-01-29-12-06-26.png)

![HighScoreActivity Online](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/Screenshot_2015-01-29-13-41-54.png)

Het highscore scherm (HighScoreActivity) bevat de top 10 met beste scores en twee knoppen: 'Back' en 'Online/My Own'. HighScoreActivity kan eigenlijk twee verschillende soorten scores laten zien, namelijk de gebruiker zijn eigen beste scores en de totale highscore online. Wanneer de gebruiker voor het eerst in het highscore scherm komt zullen eerst altijd de eigen beste scores laten zien worden. Wanneer de gebruiker dan op de 'Online' knop drukt, zal dezelfde activity opnieuw openen, alleen dan de online scores laten zien. Verder veranderd de 'Online' knop dan in de 'My Own' knop, waarmee de gebruiker weer terug kan gaan naar zijn eigen beste scores. De eigen beste scores worden opgeslagen met behulp van SharedPreferences en de online scores worden opgeslagen in een database op www.parse.com. De 'Back' knop leidt de gebruiker terug naar het beginscherm.

## Mininum Viable Product & Nice To Have Features
De features dat het Mininum Viable Product (MVP) moest bevatten:
* Een beginscherm, spelscherm, win scherm en highscore scherm.
* Het spel moest gespeeld kunnen worden (met behulp van bijvoorbeeld NumberPickers).
* Er moeten telkens nieuwe (kloppende) spellen worden bedacht.
* Het spel moest lokaal (SharedPreferences) opgeslagen kunnen worden.
* De gespeelde tijd moest gemeten kunnen worden.
* Er moesten highscores gecreëerd worden.

De Nice To Have Features (NTHF) omvatten:
* Een teller implementeren die de gespeelde tijd aan de gebruiker weergeeft.
* Een hint optie, waarbij de gebruiker een letter ruilt voor een tijdstraf.
* De highscores online opslaan, zodat verschillende spelers zichzelf tegen elkaar kunnen meten.

In principe zijn al de features van zowel het MVP als de NTHF features behaald.

## Welke extra classes zijn er gecreëerd?

Naast de vier activities zijn er nog vier classes gecreëerd:
* CreateGame.
* GameController.
* GameSavings.
* HighScoreController.

Deze vier classes zullen achtereenvolgend kort toegelicht worden:

##### CreateGame:

De CreateGame class is geïmplementeerd om alles met betrekking tot de creatie van een spel voor zijn rekening te nemen. In CreateGame zit een functie, genaamd savedGame, dat een opgeslagen spel ophaalt uit de GameSavings class.
Verder zit er een functie in genaamd newGame dat een nieuw spel bedenkt en een functie genaamd createCharacters dat een nieuw spel de bijbehorende letters geeft. Verder nog een functie genaamd createSymbols dat de symbolen als Strings omzet.  

##### GameController:

De GameController class is geïmplementeerd om een deel van de 'gameplay' op zich te nemen. Het bevat vier functies genaamd changeAnswer, wonGame, newHint en giveHint. De changeAnswer functie is gemaakt om alles door te voeren wanneer de gebruiker een van de NumberPickers scrollt. De wonGame functie controleert of het spel uitgespeeld is. De newHint functie controleert of de gebruiker nog een hint mag krijgen (maximaal vijf) en de giveHint functie geeft de gebruiker een hint en voert alles door in de onderliggende gameArrays. 

##### GameSavings:

De GameSavings class is geïmplementeerd om alles wat opgeslagen en opgehaald moet worden vanuit SharedPreferences op zich te nemen. Voor alles dat opgeslagen en opgehaald kan worden is een 'set' en een 'get' functie gecreëerd, bijvoorbeeld 'setElapsedTime' dat de gespeelde tijd van de gebruiker zal opslaan.

##### HighScoreController:

De HighScoreController class is geïmplementeerd om een groot deel met betrekking tot de highscores op zich te nemen. Het omvat vijf functies genaamd newHighScore, addLocalHighScore, addOnlineHighScore, getOnlineHighScore en convertTime. De newHighScore functie controleert of de gekregen tijd hoog genoeg is om in de highscore te komen en geeft dan ook de positie in die lijst mee. De addLocalHighScore functie voegt een nieuwe lokale highscore toe en de addOnlineHighScore functie doet dit online in de database van www.parse.com. De getOnlineHighscores functie haalt de beste 10 highscores op vanuit de online database en de convertTime functie zet de tijd van millisecondes om naar een String array met de tijd in uren, minuten en seconden.

## Waar lagen de uitdagingen?

De grootste uitdagingen in het maken van deze app zaten voornamelijk in drie punten:

* Het creëren van nieuwe kloppende spellen.
* Het maken van het spelbord.
* Het opslaan van het spel, met name online. 

Deze punten zullen achtereenvolgend toegelicht worden.

##### Nieuwe spellen creëren:

De eerste grote uitdaging zat in het genereren van nieuwe kloppende spellen. Het is namelijk zo dat er drie verschillende dingen willekeurig kunnen veranderen, namelijk de symbolen (+, -, x, :, =), de getallen en de vertaalslag van getallen naar letters. Uiteindelijk zijn er 19 verschillende varianten van het spel geïmplementeerd waarbij elke variant andere voorwaarden heeft. Juist doordat elke variant andere voorwaarden er op nahoudt, was het niet mogelijk om dit goed samen te brengen in één kort algoritme. Ze zijn dus apart uitgewerkt en bij elk nieuw spel wordt er één willekeurig uitgepakt. De varianten zijn gebaseerd op vaste plaatsen van de symbolen. De getallen en het vertalen van de getallen naar letters gebeurt telkens willekeurig.

##### Spelbord creëren:

De tweede grote uitdaging zat in het creëren van het spelbord en met name in het creëren van een invoegmethode voor de gebruiker. Doordat het spel aardig groot in omvang is past het lastig binnen het scherm van een mobiele telefoon. Daarom wilde ik niet gebruik maken van EditText boxen en een toetsenbord, omdat het toetsenbord dan ook nog extra ruimte van het scherm in zou nemen. Daarom heb ik ervoor gekozen om NumberPickers te gebruiken, waarbij de gebruiker kan scrollen naar de juiste getallen. Het bleek echter niet haalbaar om zelf een NumberPicker te creëren die bestond uit vier aparte NumberPickers. Daarom heb ik met behulp van een LinearLayout zelf negen keer vier aan elkaar geplakt. Ik heb dit helemaal uit gecodeerd in het xml bestand, omdat dit mij overzichtelijker leek dan het helemaal programmatisch te doen. Het eind resultaat is een heel framework van LinearLayouts, RelativeLayouts, TextViews en NumberPickers. Door het veelal gebruiken van 'fill_parent' past het zich wel aan op verschillende schermgroottes.  

##### Opslaan van het spel:

De derde grote uitdaging zat in het opslaan van het spel. Voor het opslaan van het spel is SharedPreferences gebruikt. Ook de lokale highscores worden lokaal met behulp van SharedPreferences bewaard. Het leren begrijpen van het werken met een database om de online scores op te slaan was een stuk lastiger.