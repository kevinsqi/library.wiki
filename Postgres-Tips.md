* Creating user/database from fresh install: https://www.codementor.io/engineerapart/getting-started-with-postgresql-on-mac-osx-are8jcopb
* Use Postico if GUI is needed (i.e. for fast prototyping)
* Group/order by first column: `GROUP BY 1`, `ORDER BY 1`
* Window functions: `MAX(created_at) OVER (PARTITION BY user_id) as max_created_at`
* Given a sequence [1, 3, 2, 3, 1, 4], calculating the differences between each adjacent pair: `SELECT num - lag(num, 1)`

### Creating fresh user and database

https://www.codementor.io/engineerapart/getting-started-with-postgresql-on-mac-osx-are8jcopb

```
createuser <username> --createdb
createdb <database_name> -U <username>
```


### Kill a postgres process

```
select * from pg_stat_activity;
select pg_cancel_backend(<procpid>);
```