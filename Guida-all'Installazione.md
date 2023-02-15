# Install Guide

## Requirements

| dependency | component | version |
| --- | --- | --- |
| nodejs | frontend | latest |
| npm | frontend | latest |
| java jdk | backend | v17 |
| maven | backend | latest |

## Instructions

### Uploaded Binary

A version of ready-to-use app is available at tags under `latest-master` tag, the file is `applicativo.jar`.
Along with it there's a snapshot of source code that has proven to be compiled successfully within our Github Action CI.

### From Source

#### Downloading Source

A version of ready-to-compile source is available at tags under `latest-master` tag.
It's a snapshot of source code that has proven to be compiled successfully within our Github Action CI.

Alternatively you may clone directly the content of repository from a commit in history that has a green mark (aka CI succeeded).

#### Building Frontend

##### Mandatory

| instruction | under windows | under linux |
| --- | --- | --- |
| enter inside `frontend/brew-day` | ```cd frontend\brew-day``` | ```cd frontend/brew-day``` |
| install npm dependencies | ```npm install``` | ```npm install``` |

##### Optional

| instruction | under windows | under linux |
| --- | --- | --- |
| run tests and coverage | ```npm run coverage``` | ```npm run coverage``` |
| build production distribution | ```npm run build``` | ```npm run build``` |
| copy built distribution inside backend build path | ```copy build ..\..\backend\brew-day-backend\src\main\resources\static``` | ```cp build ../../backend/brew-day-backend/src/main/resources/static``` |

#### Building Backend

##### Mandatory

| instruction | under windows | under linux |
| --- | --- | --- |
| enter inside `backend/brew-day-backend` | ```cd backend\brew-day-backend``` | ```cd backend/brew-day-backend``` |
| build package with maven | ```mvn verify package``` | ```mvn verify package``` |
| rename built package | ```rename target\demo-*-SNAPSHOT.jar applicativo.jar``` | ```mv target/demo-0.0.1-SNAPSHOT.jar target/applicativo.jar``` |