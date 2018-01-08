# Basics
### Access the database
* create a user (`sudo adduser username`) o use your existing one (if unsure, run `whoami`)
* add a "role" for the desired user: `sudo -u postgres createuser --interactive` and insert the username
* if needed, create a database: `sudo -u username createdb dbname`
* run psql: `sudo -u username psql -d dbname`. Note that, if the `-d` flag is omitted, psql will look for a db named as the user
* once in psql, run: `grant ALL privileges on database dbname to username;`
* once in psql, run: `alter user username with encrypted password 'passw'`

### Migration
[http://vincit.github.io/objection.js/#introduction for examples, http://knexjs.org/#Migrations]

### Tables
`create table users(

  user_id integer primary key,

  username varchar(50));

create table habits(

  user_id integer,

  foreign key (user_id) references users (user_id),

  time timestamp without time zone, 

  choice varchar(10)

);`
