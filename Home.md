### Overview
david8 - ~~the next generation Weyland Robot~~ is lightweight Python SQL builder

- I initially started this project just for fun
- Feel free to open [a bug report / feature request / question](https://github.com/d-ganchar/david8/issues)
- Dialects: [DuckDB](https://github.com/d-ganchar/david8_duckdb/wiki), [ClickHouse](https://github.com/d-ganchar/david8_clickhouse/wiki), [PostgreSQL](https://github.com/d-ganchar/david8_postgresql/wiki)
- ⚠️ Current state: still `beta`, but full [(100%) test coverage](https://coveralls.io/github/d-ganchar/david8?branch=master). The API changes infrequently. Use the [breaking change](https://github.com/d-ganchar/david8/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22breaking%20change%22) label to track backward-incompatible changes across future [releases](https://github.com/d-ganchar/david8/releases).

**IDE-friendly**

[![Screenshot-2026-06-16-15-23-40.png](https://i.postimg.cc/ncM9mdgM/Screenshot-2026-06-16-15-23-40.png)](https://postimg.cc/8jQCQb1V)

[![ide.png](https://i.postimg.cc/HjD6CrBL/ide.png)](https://postimg.cc/H8zwwkGG)

### Comparison

[SQL query](https://github.com/d-ganchar/david8/blob/main/benchmarks/test_select_benchmarks.py#L1) from _benchmarks_. Syntax comparison: [pypika](https://github.com/d-ganchar/david8/blob/main/benchmarks/select_pypika.py), [sqlalchemy](https://github.com/d-ganchar/david8/blob/main/benchmarks/select_sqlalchemy.py), [david8](https://github.com/d-ganchar/david8/blob/main/benchmarks/select_david8.py). 
`1.2.0b1` [results](https://github.com/d-ganchar/david8/actions/runs/27608205346/job/81625839492):

[![Screenshot-2026-06-17-01-03-27.png](https://i.postimg.cc/sxC0MZxH/Screenshot-2026-06-17-01-03-27.png)](https://postimg.cc/CBJ4t5jb)

| Package | Size | Commits | PR & Issues |
| ------- | ---- | ------- | ------------ |
| david8 | [![size](https://img.shields.io/github/languages/code-size/d-ganchar/david8.svg?color=green)](https://github.com/d-ganchar/david8) | [![commits](https://img.shields.io/github/commit-activity/y/d-ganchar/david8)](https://github.com/d-ganchar/david8/commits) [![last commit](https://img.shields.io/github/last-commit/d-ganchar/david8)](https://github.com/d-ganchar/david8/commits) | [![PRs](https://img.shields.io/github/issues-pr/d-ganchar/david8)](https://github.com/d-ganchar/david8/pulls) [![closed issues](https://img.shields.io/github/issues-closed/d-ganchar/david8)](https://github.com/d-ganchar/david8/issues?q=is%3Aissue+is%3Aclosed) |
| david8_clickhouse | [![size](https://img.shields.io/github/languages/code-size/d-ganchar/david8_clickhouse.svg?color=green)](https://github.com/d-ganchar/david8_clickhouse) | [![commits](https://img.shields.io/github/commit-activity/y/d-ganchar/david8_clickhouse)](https://github.com/d-ganchar/david8_clickhouse/commits) [![last commit](https://img.shields.io/github/last-commit/d-ganchar/david8_clickhouse)](https://github.com/d-ganchar/david8_clickhouse/commits) | [![PRs](https://img.shields.io/github/issues-pr/d-ganchar/david8_clickhouse)](https://github.com/d-ganchar/david8_clickhouse/pulls) [![closed issues](https://img.shields.io/github/issues-closed/d-ganchar/david8_clickhouse)](https://github.com/d-ganchar/david8_clickhouse/issues?q=is%3Aissue+is%3Aclosed) |
| david8_duckdb | [![size](https://img.shields.io/github/languages/code-size/d-ganchar/david8_duckdb.svg?color=green)](https://github.com/d-ganchar/david8_duckdb) | [![commits](https://img.shields.io/github/commit-activity/y/d-ganchar/david8_duckdb)](https://github.com/d-ganchar/david8_duckdb/commits) [![last commit](https://img.shields.io/github/last-commit/d-ganchar/david8_duckdb)](https://github.com/d-ganchar/david8_duckdb/commits) | [![PRs](https://img.shields.io/github/issues-pr/d-ganchar/david8_duckdb)](https://github.com/d-ganchar/david8_duckdb/pulls) [![closed issues](https://img.shields.io/github/issues-closed/d-ganchar/david8_duckdb)](https://github.com/d-ganchar/david8_duckdb/issues?q=is%3Aissue+is%3Aclosed) |
| david8_postgresql | [![size](https://img.shields.io/github/languages/code-size/d-ganchar/david8_postgresql.svg?color=green)](https://github.com/d-ganchar/david8_postgresql) | [![commits](https://img.shields.io/github/commit-activity/y/d-ganchar/david8_postgresql)](https://github.com/d-ganchar/david8_postgresql/commits) [![last commit](https://img.shields.io/github/last-commit/d-ganchar/david8_postgresql)](https://github.com/d-ganchar/david8_postgresql/commits) | [![PRs](https://img.shields.io/github/issues-pr/d-ganchar/david8_postgresql)](https://github.com/d-ganchar/david8_postgresql/pulls) [![closed issues](https://img.shields.io/github/issues-closed/d-ganchar/david8_postgresql)](https://github.com/d-ganchar/david8_postgresql/issues?q=is%3Aissue+is%3Aclosed) |
| pypika | [![size](https://img.shields.io/github/languages/code-size/kayak/pypika.svg)](https://github.com/kayak/pypika) | [![commits](https://img.shields.io/github/commit-activity/y/kayak/pypika)](https://github.com/kayak/pypika/commits) [![last commit](https://img.shields.io/github/last-commit/kayak/pypika)](https://github.com/kayak/pypika/commits) | [![PRs](https://img.shields.io/github/issues-pr/kayak/pypika)](https://github.com/kayak/pypika/pulls) [![closed issues](https://img.shields.io/github/issues-closed/kayak/pypika)](https://github.com/kayak/pypika/issues?q=is%3Aissue+is%3Aclosed) |

### Query example

```python
from datetime import datetime, timedelta
from david8 import get_default_qb
from david8.expressions import val, desc
from david8.functions import count
from david8.predicates import lt, gt, eq, between

qb = get_default_qb()


class Users:
    @staticmethod
    def last_active():
        end = datetime.now()
        start = end - timedelta(days=10)
        return (
            qb
            .select('*')
            .from_table('users')
            .where(
                between('last_login_day', val(str(start.date())), val(str(end.date()))),
                eq('status', val('active')),
            )
        )

query = (qb
    .with_(
        ('group_a', Users.last_active().where(lt('age', 18), gt('height', 150))),
        ('group_b', Users.last_active().where(gt('age', 30), gt('height', 170))),
    )
    .select(
        count('*').as_('total_users'),
        'age',
        'gender',
        'last_login_day',
    )
    .from_expr(
        qb
        .select('age', 'gender', 'last_login_day')
        .from_table('group_a')
        .union(qb.select('age', 'gender', 'last_login_day').from_table('group_b'))
    )
    .group_by('age', 'gender', 'last_login_day')
    .order_by(desc('total_users', 'last_login_day'))
    .limit(10)
 )


print(query.get_sql())
# WITH group_a AS (
#     SELECT * FROM users
#      WHERE last_login_day BETWEEN '2025-12-07' AND '2025-12-10'
#        AND status = 'active'
#        AND age < %(p1)s
#        AND height > %(p2)s
# ),
# group_b AS (
#     SELECT * FROM users
#      WHERE last_login_day BETWEEN '2025-12-07' AND '2025-12-10'
#        AND status = 'active'
#        AND age > %(p3)s
#        AND height > %(p4)s
# )
# SELECT count(*) AS total_users,
#                    age,
#                    gender,
#                    last_login_day
#   FROM (
#       SELECT age,
#              gender,
#              last_login_day
#         FROM group_a
#        UNION ALL
#       SELECT age, gender, last_login_day
#         FROM group_b
#  )
#   GROUP BY age,
#            gender,
#            last_login_day
#   ORDER BY total_users DESC,
#            last_login_day DESC
#   LIMIT 10
print(query.get_parameters())
# {'p1': 18, 'p2': 150, 'p3': 30, 'p4': 170}
```

### Links

- [QuickStart](https://github.com/d-ganchar/david8/wiki/Quick-Start)
- [Tests / Examples](https://github.com/d-ganchar/david8/tree/main/tests)
- [Milestones](https://github.com/d-ganchar/david8/milestones)

### Package Structure

```bash
├── core                 # core logic and dialects API
├── functions_pg_duck.py # Deprecated since 1.6.0b1, will be removed in 0.1.0. Use functions.py
# public API
├── cast_types.py        # common types: text, varchar
├── expressions.py       # common tiny sql expressions: desc(), val(), param(), interval()
├── frames.py            # window modes and frames: ROWS, RANGE, CURRENT ROW
├── functions.py         # common functions: lower(), avg(), rank()
├── joins.py             # common join types: left(), right()
├── logical_operators.py # or_(), and_(), xor()
├── param_styles.py      # QMark, Numeric, PyFormat etc
├── predicates.py        # eq(), ne(), between() etc
└── protocols
```