### CREATE TABLE AS SELECT

```python
qb.create_table_as(
   qb.select('*').from_table('users').where(eq('status', 'active')),
   'active_users',
)
# CREATE TABLE active_users AS SELECT * FROM users WHERE status = %(p1)s
# {'p1': 'active'}
```

See [test_create_table](https://github.com/d-ganchar/david8/blob/main/tests/test_create_table.py)

### DROP TABLE

```python
qb.drop().table('events')  # DROP TABLE events
```

See [test_drop_table.py](https://github.com/d-ganchar/david8/blob/main/tests/test_drop_table.py)