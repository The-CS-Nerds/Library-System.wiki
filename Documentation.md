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

[policy_definition]
p = sub, tbl, obj, act, verified # needs to be changed later on

[role_definition]
g = _, _, _, _, _, _ # unique id, student id, name, email, role, password

[policy_effect]
e = some(where (p.eft == allow))

[matchers]
m = g(r.sub, p.sub)           &&
    r.tbl == p.tbl            &&
    r.obj == p.obj            &&
    r.act == p.act
```
