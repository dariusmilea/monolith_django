1. Tech stack used
- python for services
- FastAPI for APIs
- SQLAlchemy for ORM
- Alembic (verificare daca SQLAlchemy are migrari) for db migration
- Redis client
- ratelimiting solution for FASTAPi (slowdown?)
- oauth pt security - vine cu fastapi? exista light si normal
- pydantic for DTOs, validare de payloaduri, requesturi
- swagger/openapi pt API docs
- bicrypt pt hashul de parole
- grpc client + proto
- dependency injection nu ala de fast api
- uvicorn deploy pt fast api - asgi
- makefile pt comenzi pt prettier, lint, deploy 1 sau toate, migrari
- loguru for logging

2. Communication protocols
- REST between users and Auth service
- grpc between Auth, Account and Pet services


3. Other design decisions such as coding standards like linting, typing, prettifying, CI/CD, unit testing, integration testing, version control
- Github for version control, monorepo
- Github Actions for CI/CD, build, prettifying and linting = formatting, unit testing, 
- uv pt python dependency
- ruff pt linting si prettier si typing?
- pytest for unit testing
- docker-compose for dependencies
- integration testing

4. Folder structure
/src
/src/libs    #aici avem si conectarea la db, convertor html - grpc de erori, orice shared

/src/pets
/src/pets/controllers
/src/pets/controllers/http
/src/pets/controllers/http/v1
/src/pets/controllers/grpc
/src/pets/controllers/grpc/v1
/src/pets/tests
/src/pets/services/    #aici avem bussiness logic    ;folosesc repositoryul;  putem avea metode cu versiuni daca se schimba
/src/pets/modules/     #aici facem dependecy injection  ;aici injectam repository
/src/pets/main.py

/src/auth
/src/accounts
...

/integration-tests
/e2e ???

/migrations


5. Required external services (like database or caching)
- PostgreSQL for persistent storage
- Redis for caching



trello pt next step