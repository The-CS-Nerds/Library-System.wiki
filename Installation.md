# Installation
## Docker Compose (recommended)
The frontend and backend of the system are divided into separate Docker containers. **They will NOT function separately!**
A `compose.json` file is provided for use with `docker-compose` - you should be able to use this to start the containers easily.

### From a pre-compiled image (recommended)
This will be found [here](https://github.com/orgs/The-CS-Nerds/packages?repo_name=Library-System).
However, due to a lack of releases at this stage, there are no pre-compiled builds.

### From source
First, clone our repo locally, replacing `<branch-name>` with the release you want (`main` - stable releases, `testing` - pre-releases, `dev` - active development):
`git clone --branch <branch-name> https://github.com/The-CS-Nerds/Library-System.git`

You must provide a database password for the Postgres DB. (in future, there will be an automated tool for this)
`export DB_PASS="<your-password>"`
You do not need to store this password anywhere - however, it must be present in the environment variable `DB_PASS` when you start the containers.

CD into the directory you cloned and run:
`docker-compose up`

This should automatically build the frontend and backend containers, and fetch the required `postgres` container, then start them.

## Docker (individual containers)
**This is an unsupported configuration. Our containers are designed to work together using compose, and substantial code editing may be required.**
You can build individual containers by CD'ing into their directories and running:
`docker build` as you would for a normal container.

# Setup
We recommend you set up various security features.
## ufw
Please make it so that only ports for the webapp are accessable. For security, it is recommended that you make only one computer able to access the server.
## fail2ban
