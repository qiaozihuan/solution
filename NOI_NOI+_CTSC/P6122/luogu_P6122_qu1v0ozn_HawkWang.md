容易想到费用流做法，只是复杂度不对。于是考虑模拟费用流。

对于枚举到的鼹鼠，直接找到离他最近的洞，这个在完全二叉树上是极易维护的（每个点维护他到他子树中最近的洞即可，至于祖先的可以每次查询时直接爬上去）。然后直接让其与那个洞配对，计算路径贡献。

每条边，要维护它当前流的大小，如果新路径与它当前流向反向，会提供 $-1$ 的代价（退流），否则会提供 $1$ 的代价（如题意）。之后再对其当前流向及大小进行修改。

实现，直接模拟即可，给出核心代码。

```cpp
int cul(int x){
  if (x >= 0) return 1;
  else return -1;
}
void push_up(int p){
  if (c[p]) return g[p] = 0, f[p] = p, void();
  if (g[ls(p)] + cul(edge[p][0]) < g[rs(p)] + cul(edge[p][1])) g[p] = g[ls(p)] + cul(edge[p][0]), f[p] = f[ls(p)];
  else g[p] = g[rs(p)] + cul(edge[p][1]), f[p] = f[rs(p)];
}
  for (int i = 1; i <= m; i ++){
    int p;cin >> p;
    int pos = f[p], dis = g[p], cnt = 0;
    int np = p, lst = p;
    while (np >> 1){
      int flag = np & 1;
      np >>= 1;
      cnt += cul(-edge[np][flag]);
      if (g[np] + cnt < dis) dis = g[np] + cnt, pos = f[np], lst = np;
    }
    res += dis, c[pos] --;
    for (int i = p; i != lst; i = par(i)) edge[par(i)][i & 1] --;
    for (int i = pos; i != lst; i = par(i)) edge[par(i)][i & 1] ++;
    for (int i = p; i != lst; i = par(i)) push_up(i);
    for (int i = pos; i != lst; i = par(i)) push_up(i);
    for (int i = lst; i; i = par(i)) push_up(i);
  }
```
