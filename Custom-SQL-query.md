### Example

An example of how to create any custom parameterized query

```python
import dataclasses

from david8 import get_default_qb
from david8.protocols.dialect import DialectProtocol
from david8.protocols.sql import ExprProtocol


@dataclasses.dataclass(slots=True)
class CustomQuery(ExprProtocol):
    static_param: int
    dynamic_param: str

    def get_sql(self, dialect: DialectProtocol) -> str:
        # or you can use param
        # from david8.expressions import param as p
        # alias = p(self.dynamic_param).get_sql(dialect)
        _, alias = dialect.get_paramstyle().add_param(self.dynamic_param)

        col_name = dialect.quote_ident('col_name')
        return f'CUSTOM SQL ... SELECT {self.static_param}, {alias}, {col_name}'

query = get_default_qb().query(CustomQuery(static_param=1, dynamic_param='test'))
print(query.get_sql())         # CUSTOM SQL ... SELECT 1, %(p1)s, col_name
print(query.get_parameters())  # {'p1': 'test'}
```