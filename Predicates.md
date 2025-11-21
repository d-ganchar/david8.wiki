## Overview
Use [predicates.py](https://github.com/d-ganchar/david8/blob/main/david8/predicates.py) module to compare _columns, values, parameters or function results_. Basic predicates (_without suffix_) compares a column with SQL parameter / value / expression. Example:

```python
from david8.predicates import eq
from david8.expressions import val
from david8.functions import concat

(
    qb.select(
        eq('movie', 'Aliens').as_('is_aliens'),
        eq('beer', val(0.5)).as_('is_zero_five'),
        eq('age', param(27)).as_('is_27'),
        eq('full_name', concat('name', val(' '), 'last_name')).as_('is_the_same'),
    )
).get_sql()

# SELECT movie = %(p1)s AS is_aliens, beer = 0.5 AS is_zero_five, age = %(p2)s AS is_27, 
# full_name = concat(name, ' ', last_name) AS is_the_same
# {'p1': 'Aliens', 'p2': 27}
```

Predicates with the `_c`(_columns_) suffix are used for comparison of 2 columns and accept two strings:

```python
from david8.predicates import eq_c

qb.select(eq_c('name', 'last_name').as_('is_the_same')).get_sql()
# SELECT name = last_name AS is_the_same
```

Predicates with the `_e`(_expressions_) suffix are used for SQL expressions comparison:

```python
from david8.predicates import eq_e
from david8.functions import concat
from david8.expressions import param, val

(
    qb
    .select(
        eq_e(
            concat('name', val('a string')),
            param('ridley scott'),
        ).as_('is_ridley_scott'),
        eq_e(
            concat('name', 'last_name'),
            val('second val'),
        ),
        eq_e(
            concat('name', 'last_name'),
            concat('name', 'last_name'),
        ),
    )
).get_sql()
# SELECT concat(name, 'a string') = %(p1)s AS is_ridley_scott,
# concat(name, last_name) = 'second val',
# concat(name, last_name) = concat(name, last_name)
#  {'p1': 'ridley scott'}
```

## Predicates table
| python | sql | parameters |
| :--- | :---: | ---: |
| `between('last_visit', '2023-01-01', '2024-01-01')` | `last_visit BETWEEN %(p1)s AND %(p2)s` | see [test](https://github.com/d-ganchar/david8/blob/main/tests/test_where_predicates.py) `{'p1': '2023-01-01', 'p2': '2024-01-01'}` |
| `eq('col_name', 'parameter')` | `col_name = %(p1)s` | `{'p1': 'parameter'}` |
| `le('col_name', 65)` | `col_name <= %(p1)s` | `{'p1': 65}` |
| `gt('col_name', 7)` | `col_name > %(p1)s` | `{'p1': 7}` |
| `ge('col_name', 9)` | `col_name >= %(p1)s` | `{'p1': 9}` |
| `lt('col_name', 27)` | `col_name < %(p1)s` | `{'p1': 27}` |
| `ne('col_name', 'name')` | `col_name != %(p1)s` | `{'p1': 'name'}` |
| `eq_c('column1', 'column2')` | `column1 = column2` |  |
| `le_c('column1', 'column2')` | `column1 <= column2` |  |
| `gt_c('column1', 'column2')` | `column1 > column2` |  |
| `ge_c('column1', 'column2')` | `column1 >= column2` |  |
| `lt_c('column1', 'column2')` | `column1 < column2` |  |
| `ne_c('column1', 'column2')` | `column1 != column2` |  |