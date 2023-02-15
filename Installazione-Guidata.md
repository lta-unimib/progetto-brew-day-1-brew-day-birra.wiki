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

### Dal Sorgente

#### Scaricare il Sorgente

Una versione ready-to-compile della sergente  è disponibile nei tags sotto il tag `latest-master`.
Insieme ad essa è presente uno snapshot del codice sorgente che prova il successo della compilazione con le nostre Github Action CI.

In alternativa puoi clonare direttamente il contenuto del repository da un commit nella history che ha una check verde (cioè CI con successo)

#### Building del Frontend

##### Obbligatorio

| istruzione | per windows | per linux |
| --- | --- | --- |
| spostati all'interno di `frontend/brew-day` | ```cd frontend\brew-day``` | ```cd frontend/brew-day``` |
| installa le dipendenze npm | ```npm install``` | ```npm install``` |

##### Opzionale

| istruzione | per windows | per linux |
| --- | --- | --- |
| esegui i tests e la coverage | ```npm run coverage``` | ```npm run coverage``` |
| costruzione della production distribution | ```npm run build``` | ```npm run build``` |
| copia la distribuzione costruita all'interno del path della build del backend| ```copy build ..\..\backend\brew-day-backend\src\main\resources\static``` | ```cp build ../../backend/brew-day-backend/src/main/resources/static``` |

#### Building del Backend

##### Obbligatorio

| istruzione | per windows | per linux |
| --- | --- | --- |
| spostati all'interno di  `backend/brew-day-backend` | ```cd backend\brew-day-backend``` | ```cd backend/brew-day-backend``` |
| costruzione del package con maven | ```mvn verify package``` | ```mvn verify package``` |
| rinomina il package costruito| ```rename target\demo-*-SNAPSHOT.jar applicativo.jar``` | ```mv target/demo-0.0.1-SNAPSHOT.jar target/applicativo.jar``` |