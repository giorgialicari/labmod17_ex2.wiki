# norraker; 802.753.40
![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/ref/c.PNG)
# MODELLAZIONE PIANO D'APPOGGIO
![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/1.PNG)
Partendo da un piano, si estrude con il **comando move** selezionato e **shift**.
In seguito si aggiungo 3 loop orizzontali e 3 loop verticali in corrispondenza di ogni buco presente nel piano.

# 1.GENERAZIONE BUCHI
![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/2.PNG)
Per realizzare un buco, si selezionano i _vertex_ in diagonale a due a due e si uniscono con il comando **connect**.
Poi si seleziona il _vertex_ centrale e si usa il comando **chamfer** per creare un ottagono.
Tramite _polygon_, si cancella la faccia centrale. Tramite _border_, si estrude l'ottagono con il comando **move **selezionato e** shift**. Poi, col bordo dell'ottagono selezionato, si digita **X** e il comando **cap** per chiudere la faccia. Infine si selezionano gli ottagoni e si porta il **crease** con valore 1. 

# 2.MODELLAZIONE COMPONENTE AD INCASTRO
![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/3.PNG)
Si parte da un elemento box e, dalla _modyfier list_ si sceglie edit poly. Così, si seleziona _vertex_ e sul modello si spostano contemporaneamente i vertici di interesse tramite il comando **move** e **shift** per rendere i lati obliqui. 
Poi si aggiungono loop verticali e loop orizzontali in corrispondenza dei punti dove si genereranno i buchi con il comando # **shift r**.

# 3.MODELLAZIONE COMPONENTE SOTTO IL PIANO D'APPOGGIO
![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/5.PNG)
Partendo dalla box, si procede così come fatto al punto  2.COMPONENTE AD INCASTRO. In seguito, si generano due buchi rispettivamente su ogni lato obliquo e un buco posto nel punto centrale del pezzo. 
Si usa il comando **crease** con valore **1** per i confini del pezzo e per gli ottagoni dei buchi secondo quanto spiegato al punto _1.GENERAZIONE BUCHI._

# 4.MODELLAZIONE COMPONENTE DI GIUNZIONE FRA GAMBE 
![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/7.PNG)
Si parte inizialmente da una box in cui si inclina un lato corto. Si aggiunge un loop orizzontale con il comando **shift r** e si estrude la parte bassa del componente selezionando _border_ e usando il comando **move** e **shift**. Dopodiché, si seleziona _border_, si passa alla modyfier list per la _simmetry_ e si identifica l'asse secondo il quale il componente diventa simmetrico. Si seleziona il _loop_ della _simmetry_ e lo si cancella con il comando **remove** sia su _border _che su _vertex_.

![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/8.PNG)
Poi si generano i buchi rispettivamente nei lati obliqui e uno posto centralmente secondo quanto spiegato al punto _1.GENERAZIONE BUCHI_. Infine si usa il comando **crease** con valore **1** per i confini e gli ottagoni dei buchi.

# MODELLAZIONE GAMBA DESTRA, GAMBA SINISTRA E ELEMENTO DI UNIONE
![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/9.PNG)
Si parte da una box, si clicca il tasto destro per il comando **converto to editable poly**, si seleziona il bordo e con il comando **move** e **shift **si inclina il pezzo.

![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/11.PNG)
Si aggiungono 3 loop verticali e 3 loop orizzontali in corrispondenza dei punti in cui si generano i buchi per le viti.
SI creano i loop come spiegato nel punto _1.GENERAZIONE BUCHI_. 

![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/14.PNG)
Poi si estrudono i loop con il comando **move** e **shift** e si scalano verso l'interno con il comando **scale**.

![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/13.PNG)
Con il comando **mirror** si generano le due gambe del tavolo.
Infine con il comando **attach** si congiungono le gambe selezionando i relativi bordi.
Per concludere si aggiungono i buchi nell'elemento orizzontale che congiunge le due gambe.

# TAVOLO COMPLETO 
![](https://github.com/giorgialicari/labmod17_ex2/blob/master/img/tutorial/a.PNG)




