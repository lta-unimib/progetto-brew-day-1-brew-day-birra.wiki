# Application Usage

After following the [Install Guide](https://github.com/lta-unimib/progetto-brew-day-1-brew-day-birra/wiki/Install-Guide) you will have have:

- a built backend package
- a complete setup of frontend for it to run

and optionally

- a copy of frontend inside backend package

## Run Application

### I installed from source

### Start Frontend (If-and-only-if you didn't execute optional steps)

This action is required if-and-only-if you didn't execute optional steps, because otherwise you would have already have a copy of frontend build inside backend package

| instruction | under windows | under linux |
| --- | --- | --- |
| enter inside `frontend/brew-day` | ```cd frontend\brew-day``` | ```cd frontend/brew-day``` |
| run node | ```npm run serve``` | ```npm run serve``` |

### Start Backend

| instruction | under windows | under linux |
| --- | --- | --- |
| enter inside `backend/brew-day-backend` | ```cd backend\brew-day-backend``` | ```cd backend/brew-day-backend``` |
| run java | ```java -jar target\applicativo.jar``` | ```java -jar target/applicativo.jar``` |

### I downloaded binary distribution from releases

Say you are inside the directory where you downloaded `applicativo.jar`.

| instruction | under windows | under linux |
| --- | --- | --- |
| run java | ```java -jar applicativo.jar``` | ```java -jar applicativo.jar``` |

## Access the Runtime

Just open a browser and visit `localhost:8080`.

## Pages

TODO