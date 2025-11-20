## david8
[david8](https://en.wikipedia.org/wiki/David_8) – ~~the next generation Weyland Robot~~ is lightweight Python SQL builder. I initially started this project just for fun, and I really hope it's turning out to be quite decent and visually pleasing.

I rewrote the interface many times and I might have forgotten or overlooked something in the design so feel free to open [a bug report / feature request / question](https://github.com/d-ganchar/david8/issues). Perhaps I'll have to revisit and rewrite this again, or simply let it go if it doesn't serve a useful purpose or capture anyone's interest. 🙂

Current state 💡

- Documentation in progress
- Still in `pre-alpha` but probably +- `beta`

Overview:
- Zero dependencies
- Zero global objects
- Automatic collection of SQL parameters / placeholders
- ClickHouse, PostgreSQL, DuckDB, MySQL support

[SQL query](https://github.com/d-ganchar/david8/blob/main/benchmarks/test_select_benchmarks.py#L1) from benchmarks. Syntax comparison: [pypika](https://github.com/d-ganchar/david8/blob/main/benchmarks/select_pypika.py), [sqlalchemy](https://github.com/d-ganchar/david8/blob/main/benchmarks/select_sqlalchemy.py), [david8](https://github.com/d-ganchar/david8/blob/main/benchmarks/select_david8.py). _pre-alpha_ results:

[![benchmarks.png](https://i.postimg.cc/MH2bxtRY/benchmarks.png)](https://postimg.cc/Q9mWJQfB)

See [QuickStart](https://github.com/d-ganchar/david8/wiki/Quick-Start)