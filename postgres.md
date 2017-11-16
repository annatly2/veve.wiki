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