楼下小花声称给出了一个渐进复杂度最优的做法，那我们就来个更优的做法。

第一步是用栈维护 dfs 过程中每个点的祖先，于是可以把所有询问 $(u,k)$ 登记到 $u$ 的 $k$ 级祖先处。

第二步是解决 $u$ 的 $k$ 级儿子计数问题。对于某个点 $u$，其每一级儿子数量可以看作是可以 $O(d)$（$d$ 表示树的最大深度）或 $O(s)$（$s$ 表示子树大小）合并的信息，取决于合并方式是相同位置直接相加，还是考虑其中一个子树内的点的贡献。后者的常见优化为 $O(n\log n)$ 的树上启发式合并。

考虑到信息是可减的，我们于是效仿[[NOIP2016 提高组] 天天爱打卡](https://www.luogu.com.cn/problem/P1600)和[[省选联考 2020 A 卷] 树](https://www.luogu.com.cn/problem/P6623)的做法，维护一个全局桶 $c_d$ 表示当前遍历到的所有点中深度为 $d$ 的点的数量，在每个节点处记录桶内它所关心的位置在遍历其儿子前后的值，做差即可得到子树内的答案。

时间复杂度 $O(n+q)$。代码：

```C++
#include<iostream>
#include<vector>

char bf[30000000], *ptr = bf;
void inline rd(int&x) {
    for (x=0; !isdigit(*ptr); ptr++);
    for (; isdigit(*ptr); ptr++)
        x = x * 10 + *ptr - 48;
}
const int N = 1e6;
int n, m, st[N], ct[N], ans[N], tp;
std::vector<int>g[N];
std::vector<std::pair<int, int>>q[N], h[N];
void ganc(int u) {
    for (auto[i, k] : q[u]) if (tp >= k)
        h[st[tp-k]].emplace_back(i, tp);
    else ans[i] = 1;
    for (st[tp++]=u; int v : g[u]) ganc(v);
    tp--;
}
void gans(int u) {
    for (auto[i, k] : h[u]) ans[i] = -ct[k];
    for (ct[tp++]++; int v : g[u]) gans(v); tp--;
    for (auto[i, k] : h[u]) ans[i] += ct[k];
}
int main() {
    fread(bf, 1, sizeof bf, stdin), rd(n), rd(m);
    for (int i=1, f; i<n; i++) rd(f), g[f-1].push_back(i);
    for (int i=0, u, k; i<m; i++)
        rd(u), rd(k), q[u-1].emplace_back(i, k);
    ganc(0), gans(0);
    for (int i=0; i<m; i++) printf("%d ", ans[i]-1);
}
```
