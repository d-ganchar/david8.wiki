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