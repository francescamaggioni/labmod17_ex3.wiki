Parto a modellare il lavabo da una forma cilindrica con 8 lati. I riferimenti che utilizzo sono immagini trovate sul sito di Ceramica Galassia che illustrano i dati tecnici, ma sono molto approssimative (per esempio nella sezione).
![](https://github.com/francescamaggioni/labmod17_ex3/blob/master/img/tutorial/01.png)
Con il comando SCALE modifico la forma iniziale in modo tale che ricalchi le curve del lavabo.
![](https://github.com/francescamaggioni/labmod17_ex3/blob/master/img/tutorial/02.png)
Correggo la topologia sui lati top e bottom tramite i punti, usando CONNECT e CUT. Con SCALE inizio a modellare anche la visione frontale.
![](https://github.com/francescamaggioni/labmod17_ex3/blob/master/img/tutorial/03.png)
Inserisco uno SWIFT LOOP al centro e lo scalo, in modo che applicando l’algoritmo di suddivisione la forma ricalchi quella della figura. Modifico il valore del CREASE da 0 a 1 dove necessario. 
![](https://github.com/francescamaggioni/labmod17_ex3/blob/master/img/tutorial/04.png)
![](https://github.com/francescamaggioni/labmod17_ex3/blob/master/img/tutorial/05.png)
Modello l’interno con il comando BEVEL.
![](https://github.com/francescamaggioni/labmod17_ex3/blob/master/img/tutorial/06.png)
![](https://github.com/francescamaggioni/labmod17_ex3/blob/master/img/tutorial/07.png)
Applico il TURBOSMOOTH per verificare che la forma corrisponda a quella del lavabo reale.
![](https://github.com/francescamaggioni/labmod17_ex3/blob/master/img/tutorial/08.png)
Creo l’ultimo elemento: il foro centrale. Utilizzo il comando INSET selezionando il fondo della cavità e uso SCALE.
![](https://github.com/francescamaggioni/labmod17_ex3/blob/master/img/tutorial/09.png)
Utilizzo EXTRUDE per creare la cavità e allineo i punti con il fondo (MAKE PLANAR).
![](https://github.com/francescamaggioni/labmod17_ex3/blob/master/img/tutorial/10.png)
Elimino le 2 facce corrispondenti al foro con BRIDGE. Modifico il valore del CREASE da 0 a 1 nei due bordi ottagonali del foro. 
![](https://github.com/francescamaggioni/labmod17_ex3/blob/master/img/tutorial/11.png)