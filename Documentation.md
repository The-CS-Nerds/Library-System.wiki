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