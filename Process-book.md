_Name: Jelles Wester;_
_Student-number: 10004531 (new) & 6303307 (old)_
_Course: Programming project_
_Date: 6-1-2015_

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

## Mininum Viable Product (MVP) & Nice To Have Features (NTHF)
Het MVP



Activity 1: StartScreenActivity

![Afbeelding 1](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/Startscreen.png)


Als de app opgestart wordt zal activity 1 openen, genaamd StartScreen. In deze activity zullen zich een startknop en een highscore knop bevinden. Afbeelding 1 laat de mock up uit het voorstel zien en afbeelding 2 is een screenshot van hoe het uiteindelijk is geworden.

##### Activity 2: GamePlay

![](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/GamePlay.png)

Als de gebruiker in het StartScreenActivity klikt 

Als de gebruiker op de startknop drukt zal activity 2, genaamd GamePlay openen. Deze activity zal het spelcomponent bevatten. Om het spelbord te creëeren zal hier waarschijnlijk gebruik worden gemaakt van een TableView of een GridView. Belangrijk hierbij is dat de user interface niet mag verdwijnen als de gebruiker een getal wilt invoeren. Daarom kan er niet gebruik gemaakt worden van een standaard EditText box. Hierbij komt er namelijk een toetsenbord naar voren, waarbij een deel van het speelveld van het scherm zal verdwijnen. Er zal daarom een andere manier bedacht worden om de getallen te kunnen invoeren. Het idee hierbij is dat er een soort van scrollers per letter zullen komen die de gebruiker één voor één op het juiste getal kan rollen. Zie de afbeelding hieronder als voorbeeld.

![](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/Scroller.png)

##### Activity 3: HighScore

![](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/HighScore.png)

Als de gebruiker op de high score knop drukt in activity 1 zal activity 3, genaamd HighScore openen. In deze activity worden de high scores bijgehouden. De tijd dat de speler nodig heeft om het spel af te ronden, wordt namelijk onthouden en opgeslagen in de high scores lijst.

##### Activity 4: YouWon

![](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/YouWon.png)

Als de gebruiker de oplossing vindt voor een breinbreker spel, dan opent activity 4 zich. Deze YouWon activity zal de speler feliciteren en vragen naar zijn naam op zijn high score op te slaan. Vervolgens de speler naar de HighScore activity worden geleid.

### Implementatie aandachtspunten
Er zijn een aantal punten die van belang zijn voor de implementatie van deze applicatie:

1. Allereerst zal er een algoritme bedacht moeten worden dat de puzzels genereert. Het is namelijk de bedoeling dat de gebruiker elke keer een andere puzzel kan spelen.

2. Als de gebruiker het spel afsluit, moet hij in staat zijn op een later moment weer verder te spelen. Het spelbord moet dus opgeslagen kunnen worden. Ook de highscores moeten worden onthouden. Dit alles zal met behulp van de SharedPreferences Class bewerkstelligd worden.

3. Er zal een aangepaste EditText box gecreëerd moeten worden waarbij de gebruiker getal voor getal kan scrollen. 
