# Uso dell'Applicazione

Dopo aver effettuato l'[Installazione Guidata](https://github.com/lta-unimib/progetto-brew-day-1-brew-day-birra/wiki/Installazione-Guidata) avrai a disposizione:

- il package risultato della compilazione del backend
- il setup completo del frontend per eseguirlo

e opzionalmente

- una copia del frontend dentro al package del backend

## Eseguire l'applicazione

### Ho installato dal sorgente

#### Avviare il Frontend (Solo se non hai eseguito i passaggi opzionali)

Queste istruzioni vanno eseguite se e solo se non hai effettuato i passaggi opzionali, altrimenti avrai già una copia della built del frontend all'interno del package del backend

| istruzione | per windows | per linux |
| --- | --- | --- |
| spostati all'interno di `frontend/brew-day` | ```cd frontend\brew-day``` | ```cd frontend/brew-day``` |
| esegui node | ```npm run serve``` | ```npm run serve``` |

#### Avviare il Backend

| istruzione | per windows | per linux |
| --- | --- | --- |
| spostati all'interno di `backend/brew-day-backend` | ```cd backend\brew-day-backend``` | ```cd backend/brew-day-backend``` |
| esegui java | ```java -jar target\applicativo.jar``` | ```java -jar target/applicativo.jar``` |

### Ho scaricato la distribuzione binaria dalle releases

Spostati all'interno della directory dove hai scaricato `applicativo.jar`.

| istruzione | per windows | per linux |
| --- | --- | --- |
| esegui java | ```java -jar applicativo.jar``` | ```java -jar applicativo.jar``` |

## Accedere all'applicazione

Apri il browser e visitita `localhost:8080`.

## Pagine

### Home
All'apertura dell'applicazione viene visualizzata la pagina 'Home'.
È inoltre possibile accedere a questa pagina premendo nella AppBar sul logo dell'applicazione.
Nella pagina home è possibile visualizzare due sezioni: nella prima sezione viene visualizzato il consiglio su quale ricetta è possibile eseguire con gli ingredienti posseduti nell'inventario, mentre nella seconda sezione è possibile visualizzare la ricetta che è in programma di essere eseguita.
Nel caso non sia possibile eseguire una ricetta, viene visualizzata la lista degli ingredienti con le relative quantità mancanti.

### Ricette
È possibile accedere a questa pagina premendo nella AppBar su 'Ricette'.
Nella pagina 'Ricette' è possibile visualizzare tutte le ricette che sono state create, crearne una nuova e programmare la ricetta da eseguire con la relativa quantità.
La ricerca di una ricetta può essere facilitata utilizzando il filtro per nome o ordinandole alfabeticamente per nome.
Per ogni ricetta è possibile visualizzarne i dettagli, eseguirla, modificarla o eliminarla.
Per eseguire una ricetta è necessario inserire un nome per la nuova birra. Nel caso non sia possibile eseguire una ricetta, viene visualizzata la lista degli ingredienti con le relative quantità mancanti.
Nella modifica è possibile aggiornare il nome e la descrizione della ricetta, aggiungere degli ingredienti specificandone il nome e la quantità, modificare la quantità di ogni ingrediente esistente o eliminarlo.

### Birre
È possibile accedere a questa pagina premendo nella AppBar su 'Birre'.
Nella pagina 'Birre' è possibile visualizzare tutte le birre che sono state prodotte.
La ricerca di una birra può essere facilitata utilizzando il filtro per nome e per ricetta o ordinandole alfabeticamente per nome.
Per ogni birra è possibile visualizzarne i dettagli, modificarla o eliminarla.
Nella modica si può aggiornare il nome, aggiungere delle note specificandone il tipo ed il contenuto, modificare le note già esistenti o eliminarle.

### Inventario
È possibile accedere a questa pagina premendo nella AppBar su 'Inventario'.
Nella pagina 'Inventario' si possono visualizzare tutti gli ingredienti acquistati con le relative quantità disponibili.
Dopo aver eseguito una ricetta o effettuato la spesa, l'utente può verificare le quantità rimanenti di ogni ingrediente.

### Spesa
È possibile accedere a questa pagina premendo nella AppBar su 'Spesa'.
Nella pagina 'Spesa' l'utente può creare una lista di ingredienti con le relative quantità che vuole acquistare.
Una volta acquistati, gli ingredienti saranno disponibili nella pagina 'Inventario'.

### Impostazioni
È possibile accedere a questa pagina premendo nella AppBar su 'Impostazioni'.
Nella pagina 'Impostazioni' è possibile inserire la capacità del proprio equipaggiamento ed il nome personale, impostare il colore del tema, selezionare uno sfondo, resettare la prossima ricetta da eseguire ed eliminare tutti i dati.