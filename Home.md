# DISPORRE LA FOTO
### per prima cosa disporre la foto delle forbici su un piano, per farlo creare un materiale e cambiare la diffuse, utilizzando come bitmap il jpeg dell' immagine
_____
# INIZIO MODELLAZIONE
### creare un piano che contenga tutta l'immagine del manico, aggiungere dei segmenti (4 o 5 per larghezza e lunghezza) trasformare il piano in un'editable poly (click destro_convert to_editable poly) e aggiungere un edit poly
(modify_ modify list_ edit poly) A questo punto agendo sulla modifica degli edges e utilizzando il comando cut (edit poly_edit edges_cut), iniziare ad adattare il piano alla forma del manico andando anche a creare il buco per il pollice e l'indice selezionando le facce che non servono e cliccando su "remove"
![modellazione manico partendo dal piano](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/1piano.PNG)
_____
# SIMMETRIA
### Una volta che il piano corrisponde grossomodo alla forma del manico bisogna agire sullo spessore
creare una simmetria lungo l'asse Y (modify_modify list_symmetry) in modo da avere due piani paralleli, uno di poco sotto all'altro dove la distanza tra questi equivale allo spessore delle forbici. Ll piano di simmetria si puo spostare 
e ruotare agendo su mirror (modify_modify list_symmetry_mirror)
![simmetria senza unione](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/2simmetria%20senza%20unione.PNG)
_____
# UNIONE SIMMETRIE 
### I due piani paralleli vanno ora uniti. Per farlo selezionare i bordi esterni di un piano ad esempio quello superiore, selezionare il comando sposta e tenendo premuto maiusc andare a creare un'altra sequenza di facce e spostarla verso la 
simmetria sottostante. Per avere un risultato preciso avvalersi degli snap dei vertici, facendo combaciare un vertice anche gli altri saranno automaticamente allineati.
![unione simmetrie](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/3simmetria.PNG)
_____
# TURBO SMOOTH 
### si avrà ora un manico simile all'originale ma dalla forma molto squadrata, per arrotondarlo utilizzare il comando turbo smooth (modify_modify list_symmetry_turbosmooth) con un solo grado di iterazione 
ora peò si presenta il problema opposto al precedente, la figura ha una forma troppo "molle" sopratuto sui lati esterni dove nel modello originale i bordi sono sì arrotondati ma comunque ben evidenti
![turbosmooth](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/4%20turbosmooth.PNG)
_____
# SWIFT LOOP 
### il problema si risolve introducendo il comando swift loop (edit poly_edit_swift loop) che andrà a creare degli edges di supporto che seguiranno la geometria del manico. laddove gli edges creati dallo swift loop si interrmpono è possibile
crearne di nuovi ad esempio con il comando cut o connect (edit poly_edit edges_connect). Dopo aver creato i vari loop di suporto il manico avrà angoli arrotondati come nell'oggetto originale 
![swift loop](https://github.com/lucagiussani1/labmod17_ex1/blob/master/img/tutorial/5%20swift%20loop.PNG)
_____
# CORREZIONE GEOMETRIA
### A questo punto non rimane che correggere la geometria dove non rispecchia l'originale togliendo edges non necessari (nella parte centrale del manico) e aggiungendone nelle parti che richiedono più dettaglio come nella parte superiore 
(il pezzo squadrato) ricordando che ogni facia deve avere 4 lati
![correzione loop](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/6%20correzione%20loop.PNG) 
_____
# MODELLAZIONE LAMA 
La lama si modella nello stesso modo del manico, partendo da un piano, creando una simmetria e andondole ad unire con gli snap attivi. 
la lama presdenta una lieve smussatura che le permette appunto di essere affilata e poter tagliare, per crearla ho usato un secondo edit poly ho selezionato gli edges in corrispondenza a dove doveva essere creato lo smusso e li ho 
arretrati leggermente verso il centro dell'oggettocon il comando muovi dando un'inclinazione simile a quella del modello
![smusso lama](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/8%20smusso%20lama.PNG)
_____
# COMPLETAMENTO MODELLO 
### Si unisce il manico alla lama semplicemente con il comando sposta dopo di che si crea una copia come istanza dei due oggetti uniti e la si ruota di 180 gradi
ora i due oggetti vanno attaccati usando il comando muovi attivando prima lo snap faccia in modo che coincidano perfettamente 
![copia istanza](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/9%20copia%20istanza%20Cattura.PNG)
_____
# MODELLAZIONE DEI PERNI
### il perno delle forbici non è uguale nei due lati, in un lato è un cilindro smussato e nell'altro è una vite 
Per il primo lato si crea un cilindro con 2 cap segmentes (cylinder_parameters_cap segmentes) in modo da avere un vertice centrale che poi si sposta sull'asse z verso l'alto in modo da dare alla superficie superiore una leggera curvatura
Si completa il primo perno creando poi dei loop di supporto e su usa il turbo smooth 
Per il secondo perno si parte sempre da un cilindro, in questo caso dalla forma molto schiaccia e si crea la medesima curvatura del perno precedente. Questo perno però non è altro che una vite e presenta il classico taglio per il 
cacciavite. Per crearlo, creare prima un rettangolo di edges al centro del cilindro ad esempio con lo strumento cut, selezionare tutte le facce che sono presenti all'interno del perimetro di quel rettangolo ed estruderle verso il basso 
(edit poly_edit poligon_extrude)
![creazione perni](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/10perni.PNG)
______
# UNIONE PERNI
### Si attaccano i due perni sulle rispettive lame con lo snap faccia attivo, per posizionarli esattamente come sono nella realtà rendere le lame oggetti trasparenti in modo da vedere la foto di riferimento al di sotto posizionando prima un perno, poi l'altro in modo che il suo centro sia allineato con il centro di quello precedente 
![allineamento perni](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/11perni%20allineati.PNG)