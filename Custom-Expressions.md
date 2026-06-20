Implement the `ExprProtocol()` to extend the library with custom _SQL expressions_, example:

```python
import dataclasses

from david8.predicates import between
from david8.protocols.dialect import DialectProtocol
from david8.protocols.sql import ExprProtocol


@dataclasses.dataclass(slots=True)
class AllMetricsExpr(ExprProtocol):
    start: str
    end: str

    def get_sql(self, dialect: DialectProtocol) -> str:
        return (
            qb
            .select('*')
            .from_table('metrics_v1')
            .where(between('event_date', self.start, self.end))
            .union(qb.select('*')
                   .from_table('metrics_v2')
                   .where(between('event_date', self.start, self.end))
            )
        ).get_sql(dialect)


query = (
    qb
    .insert()
    .into('processed_metrics')
    .from_expr(
        ['name', 'value', 'event_date'],
        AllMetricsExpr('2026-01-01', '2027-01-01')
    )
).get_sql()

# INSERT INTO processed_metrics (name, value, event_date)
# SELECT *
#   FROM metrics_v1
#  WHERE event_date BETWEEN %(p1)s AND %(p2)s
#  UNION ALL
# SELECT * FROM metrics_v2 WHERE event_date BETWEEN %(p3)s AND %(p4)s
# {'p1': '2026-01-01', 'p2': '2027-01-01', 'p3': '2026-01-01', 'p4': '2027-01-01'}
```