# Requisiti

| dipendenza | componente | versione | condizione |
| --- | --- | --- | --- |
| nodejs | frontend | ultima | solo per frontend |
| npm | frontend | ultima | solo per frontend |
| java jdk | backend | v17 | in ogni caso |
| maven | backend | ultima | in ogni caso |

# Istruzioni

## Codice Binario

Una versione ready-to-use è disponibile nei tags sotto il tag `latest-master` ed è il file `brewday.jar`.
Insieme ad essa è presente uno snapshot del codice sorgente che prova il successo della compilazione con le nostre Github Action CI.

Spostati all'interno della directory dove hai scaricato `brewday.jar`.

| istruzione | per windows | per linux |
| --- | --- | --- |
| esegui java | ```java -jar brewday.jar``` | ```java -jar bewday.jar``` |

Quindi visita `localhost:8080`.

## Da Sorgente

### Scaricare il Sorgente

Una versione ready-to-compile della sorgente è disponibile nei tags sotto il tag `latest-master`.
Insieme ad essa è presente uno snapshot del compilato che prova il successo della compilazione con le nostre Github Action CI.

In alternativa puoi clonare direttamente il contenuto del repository nel branch master da un commit nella history che ha una check verde (cioè CI con successo)

### Frontend e Backend separati

#### Frontend

| istruzione | per windows | per linux |
| --- | --- | --- |
| spostati all'interno di `frontend` | ```cd frontend``` | ```cd frontend``` |
| installa le dipendenze npm | ```npm install``` | ```npm install``` |
| esegui node | ```npm start``` | ```npm start``` |

Per eseguire i test usare il comando `npm run coverage`.
Avvertenze: i test sono molto pesanti a causa di JSDOM, sulla Github Action e sulle nostre macchine riescono tutti perche' sufficientemente potenti. Se si dispone di un computer troppo vecchio o poco potente e' possibile che si ottengano degli errori dettati dai timer di jest.

#### Backend

| istruzione | per windows | per linux |
| --- | --- | --- |
| spostati all'interno di  `backend` | ```cd backend``` | ```cd backend``` |
| costruisci il package con maven | ```mvn verify package``` | ```mvn verify package``` |
| rinomina il package costruito | ```rename target\backend-1.0.0.jar brewday.jar``` | ```mv target/backend-1.0.0.jar target/brewday.jar``` |
| esegui java | ```java -jar target\brewday.jar``` | ```java -jar target/brewday.jar``` |

Quindi visita `localhost:3000`.

### Applicativo integrato

#### Compilazione e avvio Applicazione

Posizionati all'interno della root del progetto

| istruzione | per windows | per linux |
| --- | --- | --- |
| compila il progetto | ```mvn clean package``` | ```mvn clean package``` |
| rinomina il package costruito | ```rename backend\target\backend-1.0.0.jar brewday.jar``` | ```mv backend/target/backend-1.0.0.jar target/brewday.jar``` |
| esegui java | ```java -jar backend/target/brewday.jar``` | ```jjava -jar backend/target/brewday.jar``` |

Quindi visita `localhost:8080`.