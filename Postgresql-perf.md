## stats

```sql
\d pg_stat_statements
```

Cache hydrate?

Extension isn't installed:

```sql
SELECT *
FROM pg_available_extensions
WHERE
    name = 'pg_stat_statements' and
    installed_version is not null;
```

If the table is empty, create the extension:

```sql
CREATE EXTENSION pg_stat_statements;
```

Additionally you will have to edit the following line in postgresql.conf

```
shared_preload_libraries = ''
```

To

```
shared_preload_libraries = 'pg_stat_statements'
```

A restart of the PSQL service is required.

## Find slow queries

```sql
SELECT substring(query, 1, 50) AS short_query,
round(total_time::numeric, 2) AS total_time,
calls,
round(mean_time::numeric, 2) AS mean,
round((100 * total_time / sum(total_time::numeric) OVER ())::numeric, 2) AS percentage_overall

FROM pg_stat_statements
ORDER BY total_time DESC
LIMIT 20;
```

## Find index problem

```sql
SELECT schemaname, relname, seq_scan, seq_tup_read, idx_scan, seq_tup_read / seq_scan AS avg
FROM pg_stat_user_tables
WHERE seq_scan > 0
ORDER BY seq_tup_read DESC;
```

## Tips

1. Aggregation fist, join later.
2. Do many things at once: Filter Where clause
