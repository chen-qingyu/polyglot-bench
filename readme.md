# polyglot-bench

同一道题——算 π——用六种语言各写一遍，比较构建时间和运行时间。

## 内容

`calc_pi.{c,cpp,d,java,py,rs}`：C、C++、D、Java、Python、Rust 六份实现，做法一致——数半径为 √N 的圆内格点数，取 `4 * hits / N`。

## 用法

```
python test_time.py
```

按提示选择：`B` 构建、`T` 测时（默认）、`C` 清理、`Q` 退出。测时前先热身一次以排除冷启动，结束后画出柱状图。

依赖：`colorama`、`matplotlib`；构建还需要 gcc、g++、dmd、rustc、javac。
