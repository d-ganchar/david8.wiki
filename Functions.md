Use [functions.py](https://github.com/d-ganchar/david8/blob/main/david8/functions.py) module to find core functions, see [test_functions.py](https://github.com/d-ganchar/david8/blob/main/tests/test_functions.py) for examples

💡 See [PostgreSQL](https://github.com/d-ganchar/david8_postgresql/wiki) and [ClickHouse](https://github.com/d-ganchar/david8_clickhouse/wiki) functions

### CAST example

```python
from david8.cast_types import integer
from david8.functions import cast

qb.select(cast('col_name', integer)).get_sql()  # SELECT CAST(col_name AS INTEGER)
```

<hr/>

### Custom function

Let's create PostgreSQL expression `CAST(json_field->>'id' AS INTEGER) > 3`: extract `id` key from `json field` and compare with an integer value:

```python
from dataclasses import dataclass
from david8 import get_default_qb
from david8.protocols.dml import FunctionProtocol
from david8.expressions import param


@dataclass(slots=True)
class MyFunction(FunctionProtocol):
    col_name: str
    json_key: str
    value: int | str

    def get_sql(self, dialect: DialectProtocol) -> str:
        return f"CAST({dialect.quote_ident(self.col_name)}->>'{self.json_key}' AS INTEGER) > {int(self.value)}"


@dataclass(slots=True)
class MyParametrizedFunction(MyFunction):
    def get_sql(self, dialect: DialectProtocol) -> str:
        quoted_col = dialect.quote_ident(self.col_name)
        parameter = param(self.value).get_sql(dialect)
        return f"CAST({quoted_col}->>'{self.json_key}' AS INTEGER) > {parameter}"


qb = get_default_qb()
qb.select(MyFunction('json_field', 'id', 3)).from_table('table').get_sql()
qb.select(MyParametrizedFunction('json_field', 'id', 3)).from_table('table').get_sql()
# [INFO]: SELECT CAST(json_field->>'id' AS INTEGER) > 3 FROM table
# {}
# [INFO]: SELECT CAST(json_field->>'id' AS INTEGER) > %(p1)s FROM table
# {'p1': 3}
```