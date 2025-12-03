david8 – ~~the next generation Weyland Robot~~ is lightweight Python SQL builder. I initially started this project just for fun, and I really hope it's turning out to be quite decent and visually pleasing.

I rewrote the interface many times and I might have forgotten or overlooked something in the design so feel free to open [a bug report / feature request / question](https://github.com/d-ganchar/david8/issues)

⚠️ Current state

- `beta`, waiting for bug reports 

**IDE-friendly**

[![ide.png](https://i.postimg.cc/HjD6CrBL/ide.png)](https://postimg.cc/H8zwwkGG)

[SQL query](https://github.com/d-ganchar/david8/blob/main/benchmarks/test_select_benchmarks.py#L1) from _benchmarks_. Syntax comparison: [pypika](https://github.com/d-ganchar/david8/blob/main/benchmarks/select_pypika.py), [sqlalchemy](https://github.com/d-ganchar/david8/blob/main/benchmarks/select_sqlalchemy.py), [david8](https://github.com/d-ganchar/david8/blob/main/benchmarks/select_david8.py). 
`0.1.0b1` [results](https://github.com/d-ganchar/david8/actions/runs/19715648690/job/56487058970):

[![beta.png](https://i.postimg.cc/52YCvxFN/beta.png)](https://postimg.cc/pmvrMMZg)

See [QuickStart](https://github.com/d-ganchar/david8/wiki/Quick-Start), [tests](https://github.com/d-ganchar/david8/tree/main/tests) and [milestones](https://github.com/d-ganchar/david8/milestones)