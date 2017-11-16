# Notes about working with PostgreSQL

## Installation

Install the latest release of version 10 on your system.
Run the Postgres server.

### Mac

```bash
$ brew install postgresql
$ brew services start postgresql
```

### Windows

[Official Download Page](https://www.postgresql.org/download/windows/)

### After Installation

Create a local user `postgres` to standardize across machines (rather than having to change the connection variables on each machine).

```bash
$ psql postgres
psql(10.1)
Type "help" for help.

postgres=# CREATE USER postgres;
CREATE ROLE
postgres=# \du
...
(displays table of users)
...
postgres=# \quit
$ 
```

## GUI Apps

Sequelize should take care of most of this for us, but it might be handy to have one of these installed anyways.

### Cross Platform

The standard GUI app for Postgres is [pgAdmin](https://www.pgadmin.org).

### Mac

[PSequel](http://psequel.com) is a slightly "nicer" Mac app, though has fewer features.