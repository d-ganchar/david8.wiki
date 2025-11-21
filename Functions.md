Use [functions.py](https://github.com/d-ganchar/david8/blob/main/david8/functions.py) module to find base functions

This is a very simple logic. You can see how to use it in [test_functions.py](https://github.com/d-ganchar/david8/blob/main/tests/test_functions.py)

<hr/>

**How to create a custom function**

Let's say we need to create something like `CAST(json_field->>'id' AS INTEGER) > 3`, PostgreSQL expression: extract `id` key from `json field` and compare with an integer value:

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
# [INFO]: SELECT CAST(json_field->>'id' AS INTEGER) > 3 FROM table {}
# [INFO]: SELECT CAST(json_field->>'id' AS INTEGER) > %(p1)s FROM table {'p1': 3}
```