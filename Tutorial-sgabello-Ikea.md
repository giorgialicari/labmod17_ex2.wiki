# norraker; 802.753.40
![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/ref/c.PNG)
## MODELLAZIONE PIANO D'APPOGGIO
![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/1.PNG)
Partendo da un piano, si estrude con il **comando move** selezionato e **shift**.
In seguito si aggiungo 3 loop orizzontali e 3 loop verticali in corrispondenza di ogni buco presente nel piano.

## GENERAZIONE BUCHI
![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/2.PNG)
Per realizzare un buco, si selezionano i _vertex_ in diagonale a due a due e si uniscono con il comando **connect**.
Poi si seleziona il _vertex_ centrale e si usa il comando **chamfer** per creare un ottagono.
Tramite _polygon_, si cancella la faccia centrale. Tramite _border_, si estrude l'ottagono con il comando **move **selezionato e** shift**. Poi, col bordo dell'ottagono selezionato, si digita **X** e il comando **cap** per chiudere la faccia. Infine si selezionano gli ottagoni e si porta il **crease** con valore 1. 

##MODELLAZIONE COMPONENTE AD INCASTRO
https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/3.PNG
Si parte da un elemento box e, dalla _modyfier list_ si sceglie edit poly. Così, si seleziona _vertex_ e sul modello si spostano contemporaneamente i vertici di interesse tramite il comando **move** e **shift** per rendere i lati obliqui. 
Poi si aggiungono loop verticali e loop orizzontali in corrispondenza dei punti dove si genereranno i buchi con il comando **shift r**.

##MODELLAZIONE COMPONENTE SOTTO IL PIANO D'APPOGGIO
### ![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/4PNG.PNG)

