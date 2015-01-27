#### Kill a postgres process
```
\x
select * from pg_stat_activity;
select pg_cancel_backend(<procpid>);
```