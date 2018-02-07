# DISPORRE LA FOTO
### per prima cosa disporre la foto delle forbici su un piano, per farlo creare un materiale e cambiare la diffuse, utilizzando come bitmap il jpeg dell' immagine
_____
# MANICO
### Con il comando swift loop creare 3 loop orizzontali e 3 loop verticali in corrispondenza di dove vogliamo 
creare il buco (nella parte centrale del manico)
Creare un cilindro con 8 lati cancellando tutte le facce tranne quella di fondo 
Con gli snap posizionare la faccia a 8 lati in mezzo ai 6 loop prima creati
Con il comando attach unire la faccia ad 8 lati al manico
Cancellare le 4 facce create dall'intersezione dei loop in modo che si abbiano 8 edges esterni e 8 
edges dell'ottagono precedentemente posizionato
Unire l'ottagono con il resto dell'oggetto con bridge, agendo sui bordi 
corrispondenti tra l'ottagono e il manico
creare un bordo inerno all' ottagono con insert e cancellare la faccia iterna
![](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/1.PNG)
ripetere lo steesso procedimento andando a bucare anche la parte opposta del manico 
quando si avranno due buchi corrispondenti in entrambi i lati unire gli edges corrispondenti con bridge
modificare la forma del buco da ottagono regolare ad una forma simile a quella del foro delle forbici agendo sui vertoci e sui bordi tramite modificatore edit poly
![](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/2.PNG)
creare edges di supporto e applicare turbosmooth
# LAMA
### La lama si modella nello stesso modo del manico, partendo da un box 
e adattando la forma aggiungendo loop e muovendo gli edges o i vertex. la lama presenta una lieve smussatura 
che le permette  di essere affilata e poter tagliare, per crearla
selezionare gli edges in corrispondenza a dove doveva essere creato lo smusso e arretrare leggermente 
verso il centro dell'oggetto con il comando muovi, dando un'inclinazione simile a quella del modello
![](https://raw.githubusercontent.com/lucagiussani1/labmod17_ex1/master/img/tutorial/3.PNG)
_____
# UNIONE  
### Si unisce il manico alla lama semplicemente con il comando sposta dopo di che si crea una copia come 
istanza dei due oggetti uniti e la si ruota di 180 gradi
ora i due oggetti vanno attaccati usando il comando muovi attivando prima 
lo snap si faccia in modo che coincidano perfettamente 
![](https://github.com/lucagiussani1/labmod17_ex1/blob/master/img/tutorial/4.PNG)
_____
# PERNI 
### il perno delle forbici non è uguale nei due lati, in un lato è un cilindro smussato e nell'altro è una vite
per il cilindro creare un cilindro di 8 lati, selezionate la faccia superiore, usare il comando estrudi e poi 
scalare la faccia estrusa, aggiungere loop di supporto (o valore di crease a 1) e applicare turbosmooth
per la vite il procedimento è il medesimo ma bisogna aggiungere due swift loop sulla parte superiore in modo da creare una faccia centrale da eliminare per avere il taglio per la vite
riampire le parti laterali vuote selezionando border e  usando il comando cap 
![](https://github.com/lucagiussani1/labmod17_ex1/blob/master/img/tutorial/5.PNG)

_____
# COMPLETAMENTO OGGETTO
### Si attaccano i due perni sulle rispettive lame con lo snap faccia attivo, per posizionarli esattamente
 come sono nella realtà rendere le lame oggetti trasparenti in modo da vedere la foto di riferimento al 
di sotto posizionando prima un perno, poi l'altro in modo che il suo centro sia allineato con il centro di 
quello precedente
![](https://github.com/lucagiussani1/labmod17_ex1/blob/master/img/tutorial/6.PNG)
![](https://github.com/lucagiussani1/labmod17_ex1/blob/master/img/tutorial/7.PNG)