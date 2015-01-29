_Name: Jelles Wester;_
_Student-number: 10004531 (new) & 6303307 (old)_
_Course: Programming project_
_Date: 6-1-2015_

## Process Book: Breinbreker

### Kort samengevat:
De breinbreker applicatie is een spelletje dat enigszins lijkt op het Sudoku spel. Het is een bestaand spel, maar tot op heden is er nog geen android applicatie van verschenen op de markt. Het spel is te zien in de onderstaande afbeelding. Het doel van het spel is om de som op te lossen. Iedere letter staat voor een cijfer en de speler moet zien te achterhalen, welke letter voor welk cijfer staat. De letters zijn wel consistent, wat betekent dat bijvoorbeeld de letter G overal voor hetzelfde cijfer staat.

![](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/Breinbreker.png)

### Hoe ziet deze app eruit? 
In dit gedeelte van het process book worden de geïmplementeerde activities apart besproken. Ook worden er screenshots laten zien van hoe het vooraf bedacht is en hoe het uiteindelijk eruit is komen te zien.

Activity 1: StartScreenActivity

![Afbeelding 1](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/Startscreen.png)
![Afbeelding 2](https://github.com/jelleswester/Breinbreker/raw/master/Pictures/Screenshot_2015-01-29-12-06-05.png)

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
