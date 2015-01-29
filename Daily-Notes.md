## Week 2

##### Maandag 12-1-2015:
- Alle 10 de varianten in de method newGame() in de GamePlayActivity gemaakt.
- SymbolsArray laten zien in TableView (findViewById).
- NumbersArray laten zien in TableView (findViewById).

##### Dinsdag 13-1-2015:
- Method NewGame() bug vrij gemaakt. 
- Code in method newGame opgeschoond.
- 9 Extra varianten toegevoegd aan NewGame(). 

##### Woensdag 14-1-2015:
- Class CreateGame() gemaakt.
- Method newGame() aan CreateGame() class toegevoegd.
- Code voor method saveGame() geschreven in CreateGame() class.
- Code voor method createCharacters() geschreven in CreateGame() class.
- Review Ramon.

##### Donderdag 15-1-2015:
- Bugs uit method createCharacters() gehaald.
- GameWon() method geschreven.
- Uitgezocht of NumberPicker haalbaar is.

##### Vrijdag 16-1-2015:
- Gewerkt aan het opslaan van numbersArray, symbolsArray en charactersArray in SharedPreferences.
- Gewerkt aan de xml layout van HighScoreActivity
- Gewerkt aan het opslaan van de HighScores in SharedPreferences.
- Presentatie in A1.22. 


## Week 3

##### Maandag 19-1-2015:
- Verder gewerkt aan het opslaan van het spel.
- NumberPickers als invoegmethode begonnen uit te werken.

##### Dinsdag 20-1-2015:
- Bugs uit NumberPickers invoegmethode gehaald.
- Het opslaan van de userinput (answersArray) voltooid.
- Methode gameWon() voltooid en getest (werkt).
- Begin gemaakt aan het synchroon kunnen scrollen van NumberPickers.

##### Woensdag 21-1-2015:
- De NumberPickers synchroon kunnen scrollen is voltooid.
- Met behulp van onScrollListener (ipv onValueChangedListener) ervoor gezorgd dat er pas gecheckt wordt of het spel is afgelopen in plaats van continu tijdens het scrollen.
- Ervoor gezorgd dat de juiste NumberPickers op 'disabled' worden gezet als het getal korter is dan vier cijfers.
- AnswersArray wordt ook geüpdatet wanneer er een willekeurige NumberPicker scrollt. 
- Review Ferron.

##### Donderdag 22-1-2015:
- Functioneel alles afgemaakt.
- Aparte Classes gecreëerd voor het opslaan met SharedPreferences (GameSavings), game control (GameController) en high score control (HighScoreController).
- Code deels opgeschoond.

##### Vrijdag 23-1-2015:
- Gewerkt aan de layout van GamePlayActivity.
- Presentatie in A1.22.
- Minimum Viable Product afgemaakt.


## Week 4

##### Maandag 26-1-2015:
- Gewerkt aan het implementeren van een hint button.

##### Dinsdag 27-1-2015:
- De werking van de hint button voltooid.
- OnvalueChangedListener voor de NumberPickers weer geïmplementeerd, omdat dat foutloos werkt in vergelijking met onScrollListener (Het enige probleem is dat hij continu checkt of het spel gewonnen is, dus dat moet nog opgelost worden).
- Online high score via Parse.com geïmplementeerd. Alleen in het ophalen van de data zit nog één bug.
- Kort aan de layout gewerkt.

##### Woensdag 28-1-2015:
- De bug opgelost met het ophalen van de high scores van Parse.com.
- De bug uit onValueChangedListener gehaald. Hij checkt nu slechts eenmalig of het spel afgelopen is nadat een NumberPicker is gescrolld.
- Een timer geïmplementeerd waar ook de 'time penalty' voor de gekregen hints aan worden toegevoegd.
- Wanneer de gebruiker een hint ontvangt wordt de betreffende NumberPicker op 'disabled' gezet, zodat de gebruiker niet per ongeluk toch die NumberPicker kan scrollen. Dit wordt ook opgeslagen zodra de gebruiker de app afsluit.
- Een hoop kleine bugs opgelost, zodat de app volledig werkend is.
- Gewerkt aan de layout.
- Review Riaan.

##### Donderdag 29-1-2015:
- Gewerkt aan het process book.
- Alle code nogmaals doorgelopen en opgeschoond.


