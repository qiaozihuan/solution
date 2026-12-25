发现可重等价于不重。类似区间覆盖考虑颜色段均摊。求解连续一段等价于求解一段前缀即 $\oplus_{i=1}^{n}i^2-(i-1)^2$。拆位考虑也行但是打表理应是第一想法。
前 $12$ 的表：```1 2 7 0 9 2 15 0 17 2 23 0```

发现规律：
```cpp
int sum(int x) {
  if (x % 4 == 0) {
    return 0;
  }
  if (x % 4 == 2) {
    return 2;
  }
  if (x % 4 == 3) {
    return 2 * x + 1;
  }
  return 2 * x - 1;
}
```
set 维护连续段做到 $O(n\log n)$。[code](https://www.luogu.com.cn/paste/xzqbwi2x)

~~顺便申请降蓝，不错的颜色段均摊板子~~。
