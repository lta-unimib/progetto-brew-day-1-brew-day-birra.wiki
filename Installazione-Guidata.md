# Instalazione Guidata

## Requisiti

| dipendenza | componente | versione |
| --- | --- | --- |
| nodejs | frontend | ultima |
| npm | frontend | ultima |
| java jdk | backend | v17 |
| maven | backend | ultima |

## Istruzioni

### Codice Binario

Una versione ready-to-use è disponibile nei tags sotto il tag `latest-master` ed è il file `applicativo.jar`.
Insieme ad essa è presente uno snapshot del codice sorgente che prova il successo della compilazione con le nostre Github Action CI.

Spostati all'interno della directory dove hai scaricato `brew-day.jar`.

| istruzione | per windows | per linux |
| --- | --- | --- |
| esegui java | ```java -jar brew-day.jar``` | ```java -jar bew-day.jar``` |


### Da Sorgente

#### Scaricare il Sorgente

Una versione ready-to-compile della sergente  è disponibile nei tags sotto il tag `latest-master`.
Insieme ad essa è presente uno snapshot del codice sorgente che prova il successo della compilazione con le nostre Github Action CI.

In alternativa puoi clonare direttamente il contenuto del repository da un commit nella history che ha una check verde (cioè CI con successo)

#### Frontend e Backend separati

##### Frontend

| istruzione | per windows | per linux |
| --- | --- | --- |
| spostati all'interno di `frontend` | ```cd frontend``` | ```cd frontend``` |
| installa le dipendenze npm | ```npm install``` | ```npm install``` |
| esegui node | ```npm start``` | ```npm start``` |

##### Backend

| istruzione | per windows | per linux |
| --- | --- | --- |
| spostati all'interno di  `backend` | ```cd backend``` | ```cd backend``` |
| costruisci il package con maven | ```mvn verify package``` | ```mvn verify package``` |
| rinomina il package costruito| ```rename target\backend-1.0.0.jar applicativo.jar``` | ```mv target/backend-1.0.0.jar target/applicativo.jar``` |
| esegui java | ```java -jar target\applicativo.jar``` | ```java -jar target/applicativo.jar``` |


#### Applicativo integrato

##### Compilazione e avvio Applicazione

Posizionati all'interno della root del progetto

| istruzione | per windows | per linux |
| --- | --- | --- |
| compila il progetto | ```mvn clean package``` | ```mvn clean package``` |
| esegui java | ```java -jar backend/target/backend-1.0.0.jar``` | ```jjava -jar backend/target/backend-1.0.0.jar``` |