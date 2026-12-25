要判断一个集合能否匹配，只需要对 $\text{H}$ 和 $\text{G}$ 分别排序，再对所有 $i$ 检查第 $i$ 个 $\text{H}$ 和第 $i$ 个 $\text{G}$ 的距离是否合法即可，正确性证明略去。

因此要求最小失配权值，设 $f_{i, j}$ 表示考虑到前 $i$ 个 $\text{H}$，前 $j$ 个 $\text{G}$ 的最小失配值。不用担心匹配不是极大的，因为不合法的情况必然不是最优解。

求最大失配权值仍然能用这个思路，但是此时必须保证剩下的牛能够匹配。因此可能出现不能钦定下一头牛失配的情况（它能和以前失配的牛匹配）。于是设 $3$ 种状态刻画这个限制：$f_{i, j}$ 表示考虑到前 $i$ 个 $\text{H}$，前 $j$ 个 $\text{G}$，没有任何额外限制时的最大失配权值；$g_{i, j}$ 定义大体不变，但是规定下一个被钦定失配的不能是 $\text{H}$ 牛（会和之前的 $\text{G}$ 匹配上），$h$ 的定义与 $g$ 相对。

则转移有如下几种：

- 当前 $\text{G}$ 牛决不会和下一个 $\text{H}$ 牛匹配上（超距），且下一个 $\text{H}$ 牛坐标大于当前 $\text{G}$ 牛，则限制可以作废，$g_{i, j} \to f_{i, j}$；类似的有 $h_{i, j} \to f_{i, j}$；
- 能匹配时可以匹配下一对牛，有 $f_{i, j}/g_{i, j}/h_{i, j} \to f_{i + 1, j + 1},g_{i + 1, j + 1},h_{i + 1, j + 1}$
- 钦定下一只牛失配。要看当前是否有限制。
- 通过一次加入多只牛，强行把当前失配的牛拉超距，使得限制无效。即 $g_{i, j} \to f_{i + cnt, j + cnt}$，$h_{i, j} \to f_{i + cnt, j + cnt}$。$cnt$ 的值和是否能转移的判断需要预处理。

最后取 $(hn, gn)$ 在三个 $\text{DP}$ 数组中的最大值即可。

```cpp
f[0][0] = 0;
for(int i = 0; i <= hn; ++i)
{
  for(int j = 0; j <= gn; ++j)
  {
    if(rmost_h[i] <= j && g[j + 1].pos > h[i].pos)
    {
      upd(f[i][j], f_h[i][j]);
    }
    if(rmost_h[i] && j < gn && abs(h[i].pos - g[j + 1].pos) <= m)
    {
      int cnt = rmost_h[i] - j;
      if(streak[i + 1][j + 1] >= cnt)
        upd(f[i + cnt][j + cnt], f_h[i][j]);
    }
    
    if(rmost_g[j] <= i && h[i + 1].pos > g[j].pos)
    {
      upd(f[i][j], f_g[i][j]);
    }
    if(rmost_g[j] && i < hn && abs(h[i + 1].pos - g[j].pos) <= m)
    {
      int cnt = rmost_g[j] - i;
      if(streak[i + 1][j + 1] >= cnt)
        upd(f[i + cnt][j + cnt], f_g[i][j]);
    }
    
    if(i < hn) upd(f_h[i + 1][j], max(f_h[i][j], f[i][j]) + h[i + 1].w);
    if(j < gn) upd(f_g[i][j + 1], max(f_g[i][j], f[i][j]) + g[j + 1].w);
    if(i < hn && j < gn && abs(h[i + 1].pos - g[j + 1].pos) <= m)
    {
      upd(f_h[i + 1][j + 1], f_h[i][j]);
      upd(f_g[i + 1][j + 1], f_g[i][j]);
      upd(f[i + 1][j + 1], f[i][j]);
    }
  }
}
cout << max({f_h[hn][gn], f_g[hn][gn], f[hn][gn]}) << '\n';
```
