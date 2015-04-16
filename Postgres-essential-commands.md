# PostGres Essential Commands

Note that many of these commands need to be executed as the postgres user (so prefix with `sudo -u postgres -i`)

### Create a new db

`createdb [dbname]`

### Restart the DB

`pg_ctl restart -D [DataDir]`

where datadir is the location if postgresql.conf, usually /etc/postgresql/VERSION/main.

