* Given a sequence [1, 3, 2, 3, 1, 4], calculating the differences between each adjacent pair: `SELECT num - lag(num, 1)`
* PARTITION BY

#### Kill a postgres process

```
select * from pg_stat_activity;
select pg_cancel_backend(<procpid>);
```