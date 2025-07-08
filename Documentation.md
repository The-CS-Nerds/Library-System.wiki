# Folder Structure:
```project-root
├── conf
│   └── db-init
│       ├── 0_roles.sql
│       └── 1_tables.sql
├── secrets
│   ├── db_pass.txt
│   └── casbin_login_pass.txt
├── src
│   ├── backend
│   │   ├── auth
│   │   │   ├── model.conf
│   │   │   ├── policy.csv
│   │   │   └── policySetup.py
│   │   ├── db.py
│   │   ├── __main__.py
│   │   └── backend.Dockerfile
│   └── frontend
│       ├── __main__.py
│       └── frontend.Dockerfile
├── example
│   └── db
│       └── configuration
├── tools
│   └── dbKeyGen.py
├── docker-entrypoint-with-secrets.sh
├── compose.yaml
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```
## `conf`:
### `db-init`:
This folder contains initiation scripts for the `db` container
#### `0_roles.sql`:
`CREATE ROLE casbin NOLOGIN;`

Creates a `casbin` role with `NOLOGIN` for table ownership

`CREATE ROLE casbin_login LOGIN PASSWORD 'casbin_login_pass';`

Creates a `casbin_login` role with a password that is changed later on

`GRANT casbin TO casbin_login;`

Grants the permissions that `casbin` has to `casbin_login`

`CREATE ROLE server_admin LOGIN PASSWORD 'SUBSTITUTE_PASSWORD';`

Creates a `server_admin` role with a password that is changed later on

`CREATE ROLE server_write LOGIN PASSWORD 'SUBSTITUTE_PASSWORD';`

Creates a `server_write` role with a password that is changed later on

`CREATE ROLE server_read LOGIN PASSWORD 'SUBSTITUTE_PASSWORD';`

Creates a `server_read` role with a password that is changed later on

#### `1_tables.sql`:

```sql
CREATE TABLE IF NOT EXISTS books ( -- Needs to be updated in future
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    isbn        TEXT UNIQUE NOT NULL,
    title       TEXT NOT NULL,
    author      TEXT NOT NULL,
    published   DATE,
    description TEXT -- Will be done in markdown... Could be auto-generated in future if need be
);
```

This creates a `books` table that has properties:
- `id`: A 64-bit integer that is unique
- `isbn`: Universal book reference value
- `title`: A string that is known as the title
- `author`: A string that denotes the author (could be changed later onto its own type)
- `published`: A date that shows when the book was published
- `description`: A piece of markdown text (could be auto-fetched in future)

## `src`:
Where all python code is stored.
### `backend`:
The service that is the basis of the entire system
#### `auth`:
##### `model.conf`:
```sql
#45 - Casbin integration
# This file configures what casbin expects - known as a model

[request_definition]
r = sub, tbl, obj, act, verified # needs to be changed later on
```
The `[request_definition]` block defines which arguments an enforcer needs to tell if the request is authorised or not
```sql
[policy_definition]
p = sub, tbl, obj, act, verified # needs to be changed later on
```
This is the same as `[request_definition]` and tells us what to put in `policy.csv`
```sql
[role_definition]
g = _, _, _, _, _, _ # unique id, student id, name, email, role, password
```
`[role_definition]` defines what data constitutes a user
```sql
[policy_effect]
e = some(where (p.eft == allow))
```
`[policy_effect]` defines what can be called in a piece of code
```sql
[matchers]
m = g(r.sub, p.sub)           &&
    r.tbl == p.tbl            &&
    r.obj == p.obj            &&
    r.act == p.act
```
`[matchers]` tells casbin what request arguments are equal to policy arguments
##### `policy.csv`:
```csv
p,librarian,books,book,add,True
p,librarian,books,book,delete,True
p,librarian,loans,loan,add,True
p,librarian,loans,loan,delete,True
p,student,books,book,read,True
p,admin,*,*,*,True
g,000000,0000,admin,admin,root
```
This file defines pre-determined roles and users and id dealt with in `policySetup.py`
##### `policySetup.py`:
```python
from pathlib import Path
import logging
import sys
import os
from casbin import Enforcer, persist
from casbin_sqlalchemy_adapter import Adapter
from sqlalchemy import create_engine
```
This imports all required dependencies
```python
log = logging.getLogger(__name__)
log_handler = logging.StreamHandler(sys.stdout)

log.addHandler(log_handler)
log.setLevel(logging.INFO)

log.info('Initiating policySetup.py')
```
This retrieves the current logging system and starts logging to it
```python
MODEL_PATH   = Path(__file__).parent / "model.conf"
POLICY_PATH = Path(__file__).parent / "policy.csv"
```
This sets the paths of `model.conf` and `policy.csv` as variables
```python
DSN = f"postgresql+psycopg://{"casbin_login"}:{os.environ["CASBIN_LOGIN_PASS"]}@{os.environ["DB_HOST"]}:{os.environ["DB_PORT"]}/{os.environ["DB_NAME"]}"
```
This creates a variable for all required data to log onto the Postgres db
```python
engine  = create_engine(DSN, future=True)
DSN.delete()
adapter = Adapter(engine)
```
This configures an engine, deletes `DSN` after use and then makes an adapter based off that engine
```python
enforcer = Enforcer(str(MODEL_PATH), adapter, auto_save=False)
enforcer.load_policy()
db_enforcer = Enforcer(str(MODEL_PATH), adapter, auto_save=False)
file_enforcer = Enforcer(str(MODEL_PATH), str(POLICY_PATH))
```
This creates a casbin enforcer based on `MODEL_PATH` and then creates db and file enforcers
```python
for rule in file_enforcer.get_policy():
    if not db_enforcer.has_policy(*rule):
        db_enforcer.add_policy(*rule)
for link in file_enforcer.get_named_grouping_policy():
    if not db_enforcer.has_grouping_policy(*link):
        db_enforcer.add_grouping_policy(*link)
```
This gets all of the rules and users in `policy.csv` and writes them to casbin
#### `__main__.py`:
```python
import yaml
import logging
import time
import sys
from flask import Flask
from flask_restful import Resource, Api

import db
```
This imports the usuals
```python
log = logging.getLogger(__name__)
log_handler = logging.StreamHandler(sys.stdout)

formatter = logging.Formatter('%(asctime)s %(levelname)s %(message)s')
log_handler.setFormatter(formatter)

log.addHandler(log_handler)
log.setLevel(logging.INFO)
```
This sets up logging
```python
log.info('Creating Flask API...')
app = Flask(__name__)
api = Api(app)
```
This sets up a Flask API app (fully set up at a later point)
```python
class getBookByISBN(Resource):
    def get(self, isbn):
        return db.getBookData(isbn = int(isbn))
```
This creates a `getBookByISBN` class to find books by their isbn using the `.get(self, isbn)` function
```python
class getBookByName(Resource):
    def get(self, name):
        return db.getBookData(name = str(name))
```
This creates a `getBookByName` class to find books by their name using the `.get(self, name)` function
```python
class getBookByID(Resource):
    def get(self, id):
        return db.getBookData(id = int(id))
```
This creates a `getBookByID` class to find books by their name using the `.get(self, id)` function
```python
api.add_resource(getBookByISBN, '/Book/getByISBN')
api.add_resource(getBookByName, '/Book/getByName')
api.add_resource(getBookByID, '/Book/getByID')
```
This adds the `getBookByISBN`, `getBookByName` and `getBookByID` classes to the api
```python
if __name__ == '__main__':
    app.run()
```
Runs the api
#### `backend.dockerfile`:
```dockerfile
FROM python:3-alpine3.21
```
Builds this image from python-alpine3.21 (a slimmed-down docker python image)
```dockerfile
WORKDIR /src

COPY requirements.txt requirements.txt
RUN pip install --no-cache-dir --require-hashes --force-reinstall -r requirements.txt
```
Sets its directory to `src` and builds all required dependencies securely by using the `--require-hashes` flag 
```dockerfile
RUN adduser --disabled-password --gecos '' appuser \
 && chown -R appuser /src
USER appuser

ADD ./* ./
```
Creates a default user for the code to run as
#### `db.py`:
```python
import logging
import psycopg
import os

from casbin import Enforcer
```
This imports all of the usuals
```python
log = logging.getLogger(__name__)
```
This sets up logging
```python
db_pass = os.environ['DB_PASS']
```
This sets the `db_pass` variable to the environment variable set in `docker-entrypoint.sh`
```python
def sendSQLCommand(command, userID, table, verified = True, fetch = 1): # NO USER INPUT SHOULD BE SENT DIRECTLY HERE
```
Defines the `sendSQLCommand` function
```python
    verb = command.strip().split()[0].upper()
    action_map = {
        "SELECT": "read",
        "INSERT": "write",
        "UPDATE": "write",
        "DELETE": "delete", #@HippoProgrammer Please update this as I know not much SQL
    }
    action = action_map.get(verb)
```
This strips the first word of the SQL command and checks it in the `action_map` dictionary. This then will tell casbin what the command will do
```python
    if Enforcer.enforce(userID, table, "*", action, verified):
        log.debug("User is authorized to perform this action")
        log.info('Connecting to postgres DB...')
        with psycopg.connect(f"postgres://library:{db_pass}@db:5432/library") as conn: # create a connection to the db
            db_pass.delete()
```
This then checks with casbin if the user is authorised (not authenticated) to perform the action. If so, a new connection is created and the `db_pass` variable is deleted
```python
            try:
                log.info('Connected to postgres DB.')
                log.info('Opening cursor...')
                with conn.cursor() as cur: # open a cursor
                    log.info('Opened cursor.')
                    cur.execute(command)
                    log.info('Sent command.')
                    if fetch == 1:
                        return cur.fetchone()
                    elif fetch > 1:
                       return cur.fetchmany(fetch)
                    elif fetch == 0:
                        return None
                    elif fetch == -1:
                        return cur.fetchall()
                    else:
                        raise APIException('Invalid fetch value provided to sendSQLCommand.')
            except Exception as e:
                conn.rollback()
                log.error(e)
            else:
                conn.commit()
                log.info('Committed.')
            finally:
                conn.close()
                log.info('Connection closed.')
```
This code runs the SQL command
```python
    else:
        log.error("User is not authorized to perform this action")
```
Should the user not be authorised to perform this command, an error is raised
#### `requirements.in` and `requirements.txt`:
These files are for listing requirements. `requirements.txt` is created using the command `pip-compile --generate-hashes requirements.in`
### frontend:
This folder is for storing fronted source code
#### `__main__.py`:
```python
from flask import Flask
import logging, sys
import requests
```
This imports the usualls
```python
log = logging.getLogger(__name__)
log_handler = logging.StreamHandler(sys.stdout)

formatter = logging.Formatter('%(asctime)s %(levelname)s %(message)s')
log_handler.setFormatter(formatter)

log.addHandler(log_handler)
log.setLevel(20)
```
This sets up logging
```python
if __name__ == "__main__":
    log.info('Creating Flask app...')

    # Create a flask app
    app = Flask(__name__)
    log.info('Created Flask app.')

    log.info('Creating page decorators...')
    # Create a home page
    @app.route("/")
    def index():
        return "<p>Under Construction</p>"

    log.info('Created page decorators.')
    log.info('Frontend exited.')
```
This creates basic "Under Construction" response
#### `frontend.dockerfile`:
```bash
FROM python:3-alpine3.21
```
Builds this image from python-alpine3.21 (a slimmed-down docker python image)
```dockerfile
WORKDIR /src

COPY requirements.txt requirements.txt
RUN pip install --no-cache-dir --require-hashes --force-reinstall -r requirements.txt
```
Sets its directory to `src` and builds all required dependencies securely by using the `--require-hashes` flag 
```dockerfile
RUN adduser --disabled-password --gecos '' appuser \
 && chown -R appuser /src
USER appuser

ADD ./* ./
```
Creates a default user for the code to run as
#### `requirements.in` and `requirements.txt`:
These files are for listing requirements. `requirements.txt` is created using the command `pip-compile --generate-hashes requirements.in`
# `.gitignore`
```gitignore
logs/**
config/*.yaml
!config/example*
secrets/
*/__pycache__/**
```
A github file that stops logs, config, secrets and pycache from being pushed to git
# `compose.yaml`:
A docker file that tells docker what to do when you run `docker compose up`
```bash
services:
  frontend:
    entrypoint: ["docker-entrypoint.sh"] # Frontend webapp
    container_name: frontend
    #image: library-system/frontend
    build: 
      context: ./src/frontend # Container is built dynamically from source
      dockerfile: frontend.Dockerfile
    ports: # Ports where webapp will run
      - "443:443" # HTTPS traffic for serving webapp
    networks:
      - backend
      - casdoor
    restart: unless-stopped
    depends_on:
      backend:
        condition: service_started
    command: ["python","/src/__main__.py"]
```
Sets up the frontend container to build off `src/frontend/frontend.Dockerfile` with `HTTPS` ports `443:443`. It links it to the `casdoor` and `backend` networks and will restart unless it is stopped or backend is not running. It is configured with entrypoint `docker-entrypoint.sh` which will run before container build.
```bash
  backend: # Backend
    entrypoint: ["docker-entrypoint.sh"]
    container_name: backend
    #image: library-system/backend
    build: 
      context: ./src/backend # Container is built dynamically from source
      dockerfile: backend.Dockerfile
    networks:
      - backend
      - db
      - casdoor
    restart: unless-stopped
    environment:
      DB_HOST: db
      DB_PORT: 5432
    command: ["python","/src/__main__.py"]
    secrets:
      - db_pass
    depends_on:
      db:
        condition: service_healthy
```
This sets up the `backend` container based on `src/backend/backend.dockerfile` running, connected to `backend`, `db` and `casdoor` in networks and depending on the `db` container being healthy. It is configured with entrypoint `docker-entrypoint.sh` which will run before container build.
```bash
  db: # Database
    image: postgres:17.5-alpine3.21  # Using alpine Postgres image
    networks:
      - db
    restart: unless-stopped
    volumes:
      - pgdata:/var/lib/postgresql/data
      - db-init:/docker-entrypoint-initdb.d:ro # Init scripts for postgres
    environment:
      POSTGRES_USER:     library
      POSTGRES_PASSWORD_FILE: /run/secrets/db_pass   
      POSTGRES_DB:       library

    secrets:
      - db_pass
      - casbin_login_pass

    healthcheck:
      test: ["CMD", "pg_isready", "-U", "library"]
      interval: 10s
      retries: 5
```
This sets up the `db` container which runs `postgres:17.5-alpine3.21`. It mounts 2 volumes: `pgdata` and `db-init`, the latter provides the initiation `.sql` scripts.
```bash
  casdoor:
    image: casbin/casdoor:v1.960.0
    networks:
      - casdoor
    restart: unless-stopped
    depends_on:
      backend:
        condition: service_started
      
networks:
  backend:
    driver: bridge
  db:
    driver: bridge
  casdoor:
    driver: bridge

volumes:
  pgdata:
  db-init:

secrets:
  casbin_login_pass:
    file: ./secrets/casbin_login_pass.txt
  db_pass:
    file: ./secrets/db_pass.txt
```
This sets up the casdoor container which has not been configured or integrated yet.
# `dbKeyGen.py`:
```python
from secrets import token_urlsafe
import os

os.makedirs("secrets", exist_ok=True)

with open("secrets/db_pass.txt", "w") as f:
    f.write(token_urlsafe(512))

with open("secrets/casbin_login_pass.txt", "w") as f:
    f.write(token_urlsafe(512))
```
This code creates a secrets directory and writes 2 512 byte passwords to them.
# `docker-entrypoint.sh`:
```bash
set -euo pipefail#

python3 dbKeyGen.py

export DB_PASS="$(< /run/secrets/db_pass)"
export CASBIN_LOGIN_PASS="$(< /run/secrets/casbin_login_pass)"

export DB_HOST="${DB_HOST:-localhost}"
export DB_PORT="${DB_PORT:-5432}"
export DB_NAME="${DB_NAME:-library}"

exec /usr/local/bin/docker-entrypoint.sh "$@"

delete /run/secrets/db_pass
```
This is a `docker-entrypoint` script that runs `dbKeyGen.py` and exports the values it generates to env variables

