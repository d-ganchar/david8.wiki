💡 See: [where()](https://github.com/d-ganchar/david8/wiki/DQL#where)

### UPDATE

```python
from david8.expressions import val
from david8.functions import concat, max_
from david8.predicates import eq


(
    qb
    .update()
    .table('tbl')
    # by default second argument works as a SQL parameter
    .set_('name', 'new name')
    .set_('age', 27)
    # but you can also use functions
    .set_('full_address', concat('billing', val('. '), 'shipping'))
    # ... and subqueries
    .set_(
        'max_spend',
        qb.select(max_('spend')).from_table('orders').where(eq('user_id', 1))
    )
    .where(eq('name', ''))
).get_sql()
# UPDATE tbl SET name = %(p1)s, age = %(p2)s, 
#                full_address = (concat(billing, '. ', shipping)),
#                max_spend = (SELECT max(spend) FROM orders WHERE user_id = %(p3)s)
#  WHERE name = %(p4)s
# {'p1': 'new name', 'p2': 27, 'p3': 1, 'p4': ''}
```

💡 See [PostgreSQL](https://github.com/d-ganchar/david8_postgresql/wiki) and [ClickHouse](https://github.com/d-ganchar/david8_clickhouse/wiki/DQL) functions

### DELETE

```python
(
   qb
   .delete()
   .from_table('movie')
   .where(eq('name', ''), le('year', 1888))
).get_sql()
# DELETE FROM movie WHERE name = %(p1)s AND year <= %(p2)s
# {'p1': '', 'p2': 1888}
```

### INSERT

```python
qb.insert().into('table_name').value('col1', 'val1').value('col2', 2).get_sql()
# INSERT INTO table_name (col1, col2) VALUES (%(p1)s, %(p2)s)
# {'p1': 'val1', 'p2': 2}

(
    qb
    .insert()
    .into('movie', 'art')
    .columns('name', 'year')
    .from_select(qb.select('name', 'year').from_table('old_movie').where(ne('name', '')))
).get_sql()
# INSERT INTO art.movie (name, year) SELECT name, year FROM old_movie WHERE name != %(p1)s
# {'p1': ''}
```