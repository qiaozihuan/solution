## [CERC2018] The Lord of the Kings

前置知识：[最小斯坦纳树](https://www.luogu.com.cn/problem/P6192)。

这个题建图比较麻烦，要根据不同棋子的走法连边。

其中主教和后的走法有斜线，斜线上的点 $i,j$ 符合 $\forall i, j$ 有 $x_i+y_i=x_j+y_j \text{ or } x_i-y_i=x_j-y_j$，可以根据这个连边。我的建图是 $O(N^4)$ 的，可以有 $O(N^3)$ 写法。

具体看代码：

```cpp
// 二维转一维
int To(int x, int y) { return (x - 1) * lie + y; }
// 王的走法
const int KingDx[8] = {0, 1, 1, 1, 0, -1, -1, -1};
const int KingDy[8] = {1, -1, 0, 1, -1, -1, 0, 1};
// 骑士走法
const int KnightDx[8] = {1, 2, 2, 1, -1, -2, -2, -1};
const int KnightDy[8] = {-2, -1, 1, 2, 2, 1, -1, -2};
// 加边
void Add(int u, int v) {
  e[u].push_back(v);
  e[v].push_back(u);
}

// 以下在主函数中
for (int i = 1; i <= hang; ++i)
for (int j = 1; j <= lie; ++j) {
  if (op == 'R') {
    for (int x = 1; x <= hang; ++x)
      for (int y = 1; y <= lie; ++y) {
        if ((x != i || y != j) && (x == i || y == j))
          Add(To(i, j), To(x, y));
      }
  }
  if (op == 'Q') {
    for (int x = 1; x <= hang; ++x)
      for (int y = 1; y <= lie; ++y) {
        if ((x != i || y != j) &&
            (x == i || y == j || x + y == i + j || x - y == i - j))
          Add(To(i, j), To(x, y));
      }
  }
  if (op == 'B') {
    for (int x = 1; x <= hang; ++x)
      for (int y = 1; y <= lie; ++y) {
        if ((x != i || y != j) && (x + y == i + j || x - y == i - j))
          Add(To(i, j), To(x, y));
      }
  }
  if (op == 'K') {
    for (int k = 0; k < 8; ++k) {
      int x = i + KingDx[k], y = j + KingDy[k];
      if (1 <= x && x <= hang && 1 <= y && y <= lie)
        Add(To(i, j), To(x, y));
    }
  }
  if (op == 'N') {
    for (int k = 0; k < 8; ++k) {
      int x = i + KnightDx[k], y = j + KnightDy[k];
      if (1 <= x && x <= hang && 1 <= y && y <= lie)
        Add(To(i, j), To(x, y));
    }
  }
}
```

然后跑一个点权的最小斯坦纳树即可：

```cpp
for (int i = 0; i < k; ++i) f[1 << i][poi[i]] = 1;
for (int mask = 0; mask < (1 << k); ++mask) {
  for (int i = 1; i <= n; ++i) {
    for (int sub = mask; sub; sub = (sub - 1) & mask)
      f[mask][i] = std::min(f[mask][i], f[sub][i] + f[mask ^ sub][i] - 1);
    // 这里 -1 是因为 f[sub][i] 和 f[mask ^ sub][i] 都计算了 i
    if (f[mask][i] < Inf) q.push({-f[mask][i], i});
  }
  for (int i = 1; i <= n; ++i) vis[i] = false;
  while (!q.empty()) {
    x = q.top().second;
    q.pop();
    if (!vis[x]) {
      vis[x] = true;
      for (int y : e[x])
        if (f[mask][y] > f[mask][x] + 1) {
          f[mask][y] = f[mask][x] + 1;
          if (!vis[y]) q.push({-f[mask][y], y});
        }
    }
  }
}
```

最后统计答案，注意起点不计入答案，要在判断无解后答案减去 $1$。

```cpp
ll res = Inf;
for (int i = 1; i <= n; ++i) res = std::min(res, f[(1 << k) - 1][i]);
printf("%lld\n", res == Inf ? -1 : res - 1);
```

这样就做完了。

双倍经验：[P4294 WC2008 游览计划](https://www.luogu.com.cn/problem/P4294)，这个题比本题建图较简单，但是要输出方案。
