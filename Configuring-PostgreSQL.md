# Basics
### Access the database
* create a user (`sudo adduser username`) o use your existing one (if unsure, run `whoami`)
* add a "role" for the desired user: `sudo -u postgres createuser --interactive` and insert the username
* if needed, create a database: `sudo -u username createdb dbname`
* psql: `sudo -u username psql -d dbname`. Note that, if the `-d` flag is omitted, psql will look for a db named as the user.

### Migration
[http://vincit.github.io/objection.js/#introduction for examples, http://knexjs.org/#Migrations]

