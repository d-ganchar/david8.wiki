## args

By default, the method uses strings as column names:

```python
query1 = qb.select('col1', 'col2').from_table('table1', 'alias', 'db2')
query2 = qb.select('*').from_query(query1)
query1.get_sql()
query2.get_sql()
# SELECT col1, col2 FROM db2.table1 AS alias
# SELECT * FROM (SELECT col1, col2 FROM db2.table1 AS alias)

data = {
    'name': True,
    'last_name': True,
    'age': None,
    'nationality': None,
}

query = qb.select().from_table('users')
for col, flag in data.items():
    if flag:
        query.select(col)

query.get_sql()
# SELECT name, last_name FROM users {}
```

Use `val()`, `col()` and `param()` from [expressions.py](https://github.com/d-ganchar/david8/blob/main/david8/expressions.py) module to put specific expressions into a query. Example:

```python
from david8.expressions import val, param, col

qb.select(
    val('static-text').as_('alias1'),
    param('one').as_('alias2'),
    col('col1').as_('alias3'),
    param(0.5),
    param(1),
).get_sql()
# [INFO]: SELECT 'static-text' AS alias1, %(p1)s AS alias2, col1 AS alias3, %(p2)s, %(p3)s {'p1': 'one', 'p2': 0.5, 'p3': 1}
```

See how [predicates](https://github.com/d-ganchar/david8/wiki/Predicates) works

## union()

```python
(
    qb
    .select('col1')
    .from_table('table1')
    .union(qb.select('col2').from_table('table2'))
    .union(qb.select('col3').from_table('table3'), all_flag=False)
).get_sql()
# [INFO]: SELECT col1 FROM table1 UNION ALL SELECT col2 FROM table2 UNION SELECT col3 FROM table3 {}
```

## with_()

```python
(
    qb
    .with_(
        ('alias1', qb.select(col('col1').as_('fixed')).from_table('table1')),
        ('alias2', qb.select(col('col2').as_('fixed')).from_table('table2')),
        # ...
    )
    .select('*').from_table('table1')
    .union(qb.select('*').from_table('table2'))
).get_sql()
# [INFO]: WITH alias1 AS (SELECT col1 AS fixed FROM table1), alias2 AS (SELECT col2 AS fixed FROM table2) 
#  SELECT * FROM table1 UNION ALL SELECT * FROM table2 {}
```

## join()

Use `left()`, `right()` and `inner()` from [joins.py](https://github.com/d-ganchar/david8/blob/main/david8/joins.py) module to join tables:

```python
from david8.joins import left, right, inner
from david8.predicates import eq_c

(
    qb
    .select('*')
    .from_table('order_contacts', alias='oc')
    .join(inner().table('order_details').as_('od').using('order_id', 'user_id'))
).get_sql()
# SELECT * FROM order_contacts AS oc INNER JOIN order_details AS od USING (order_id, user_id)

(
    qb
    .select('*')
    .from_table('table1', alias='t1')
    .join(left().table('table2').as_('t2').on(eq_c('t1.col1', 't2.col1'), eq_c('t1.col2', 't2.col2')))
    .join(right().table('table3').as_('t3').on(eq_c('t1.col1', 't3.col3'), eq_c('t1.col2', 't3.col3')))
).get_sql()
# SELECT * FROM table1 AS t1 LEFT JOIN table2 AS t2 ON (t1.col1 = t2.col1 AND t1.col2 = t2.col2)
# RIGHT JOIN table3 AS t3 ON (t1.col1 = t3.col3 AND t1.col2 = t3.col3)
```