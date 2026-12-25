这是官方题解由 DeepSeek-Reasoner 转为简体中文后的文章。

### Subtask 1

$D = 1$ 就是单纯的最小生成树问题，直接使用 Kruskal 或其他算法即可。

### Subtask 2

所有边的右界皆为 $d$ 就意味着我们只需要考虑加边操作，不用考虑删边。注意到若现在我们已经有了时间 $t$ 的最小生成树，那在时间 $t + 1$ 时我们只需要考虑位于时间 $t$ 的最小生成树的边以及在此时间点新增的边即可，这样总共只需要考虑最多 $nd + m$ 条边。使用 kruskal 算法找最小生成树的话，在事先将边照边权排好的情况下即可在 $O(m\log m + (nd + m)\alpha(n))$ 的时间内解决这笔子任务。

### Subtask 3

在这笔子任务中，每一条边被加到图上后就不会被删除了。为了方便，我们暂时假设每条边的权重 $w_i$ 皆相异，实际上对于 $w_i$ 相同的边，以它们的编号大小关系决定优先级即可，在这样的假设下，任意时刻的最小生成森林是唯一的。

对于一条边 $i$ 来说，它会出现在最小生成森林上的条件是「在由所有此时存在的权重 $< w_i$ 的边构成的子图上，$u_i$ 和 $v_i$ 不连通」，而权重 $< w_i$ 的边也只会增加不会删除，因此会存在一个时间点 $t_i$，使得从 $t_i$ 这个瞬间起，$< w_i$ 的边可以使得 $u_i,v_i$ 连通、在此时间点前则不连通。如果 $i$ 有任何时候会在最小生成森林上，则 $[l_i,t_i)$ 就是它在最小生成森林上的时段，如果 $i$ 从来不在最小生成森林上，我们令 $t_i=l_i$。

我们的目标变成了找到所有的 $t_i$，考虑以下的分治法，我们的分治 function $\text{solve}(L, R, S)$ 的参数有一个时间区间 $[L,R]$、一个边的集合 $S$，集合 $S$ 中的边 $i$ 满足我们已知 $L \leq t_i \leq R$，这个 function 要找到所有 $S$ 中的 $i$ 的 $t_i$。

如果 $L=R$，那么 $S$ 中的 $i$ 答案自然都是 $t_i=L=R$。否则，令 $M=\lfloor (L+R)/2 \rfloor$，我们要对于每个 $i \in S$ 判断是否 $t_i \leq M$，方法是想办法判断时间点 $M$ 时 $i$ 是否在最小生成森林上，是的话代表我们知道 $t_i > M$、反之我们知道 $t_i \leq M$，令 $t_i \leq M$ 的边为 $S_L$、$t_i > M$ 的为 $S_R$，递归调用 $\text{solve}(L, M, S_L)$ 与 $\text{solve}(M + 1, R, S_R)$ 即可。

如果 $i \in S$ 的 $l_i$ 超过 $M$，根据定义 $t_i > M$，可以直接往 $S_R$ 放。至于其他满足 $l_i \leq M$ 的 $i \in S$，要怎么判断 $i$ 在时间点 $M$ 时是否在最小生成森林上呢？在分治法的过程中，我们此时会知道所有的边 $j$ 是 $t_j < L$、$t_j > R$ 还是 $t_j \in [L,R]$：
- 对于 $t_j < L$ 的边，它们在时间点 $M$ 时肯定都不在最小生成森林上，自然也不影响 $S$ 中的边能不能在最小生成森林上，我们可以直接不管它们。
- 对于 $t_j > R$ 且 $l_j \leq M$ 的边，它们在时间点 $M$ 时肯定都在最小生成森林上，所以要是这些边构成的子图（是一个森林）会使任何一条边 $i \in S$ 的两端连通，那 $i$ 在时间点 $M$ 就不可能最小生成森林上。我们把这个森林叫作 $T$。
- 对于 $t_j \in [L,R]$ 的边，也就是 $j \in S$，它们可能在也可能不在最小生成森林上。

只考虑 $l_i \leq M$ 的 $i \in S$，若先把在 $T$ 中属于同一连通块的节点缩成一个点，然后求这些被考虑的边 $i$ 构成的最小生成森林，在这之中的 $i$ 就会在时间点 $M$ 时整张图的最小生成森林上，反之则不会。如果可以先把 $T$ 的连通块缩好，并且边都有先照边权排序了，这一步就只要花某种跟 $\lvert S \rvert$ 有关的时间。

最后剩下的问题是怎么先把 $T$ 中的连通块缩起来，我们维护一个 global 的 disjoint set data structure，我们希望在调用 $\text{solve}(L,R,S)$ 时，这个 disjoint set data structure 维护的是 $T$ 的连通状况，在递归调用 $\text{solve}$ 时，先递归右边再递归左边，递归左边之前，union 所有 $S_R$ 中的边的两端点，这样往左边递归时，disjoint set data structure 维护的正好就是我们要的 $T$。return 时也不用 undo 本来的操作。

在一个 $\text{solve}$ 中找缩点后 $l_i \leq M$、$i \in S$ 的边 $i$ 构成的最小生成森林时，如果事先把边按边权排好了，使用 Kruskal 算法只要花费均摊 $O(\|S\| \alpha(n))$ 的时间，每条边 $i$ 至多出现在 $S$ 里 $O(\log m)$ 次，因此总时间复杂度是 $O(m\ \alpha (n) \log m)$。


### Subtask 4

这笔子任务中所有边权皆为 $1$，也就代表我们只需要判断每个时间点图是否连通，如果连通的话答案为 $n - 1$，否则为 $-1$。

我们考虑分治，定义递归 function $\text{solve}(L, R, E)$ 会处理所有 $L \leq t \leq R$ 的时间点的答案，且 $E$ 为目前还需要考虑的边集合们。接着我们会依序进行以下步骤：令 $M = \lfloor\frac{L + R}{2}\rfloor$，首先我们跑过每一条边，将边分为两类：第一类是完全出现在时间区间 $[L, R]$ 内的，第二类是剩下的。对于第一类的边，既然这条边会出现在 $[L, R]$ 的所有的时间点，那我可以直接把这条边连接的两个点缩成一个点。对于剩下的边，令 $E_L$ 为会出现在时间区间 $[L, M]$ 的边集合，$E_R$ 为会出现在时间区间 $[M + 1, R]$ 的边集合们，接着只要再调用 $\text{solve}(L, M, E_L)$ 与 $\text{solve}(M + 1, R, E_R)$ 就可以完成递归了。而当 $L = R$ 时，我们只要判断现在是不是那 $n$ 个点已经缩成一个点即可判断时间点 $L$ 是否连通。

但目前还有两个问题：第一个是要怎么把第一类的边的两个点缩起来，第二个是这样的复杂度是多少。对于第一个问题，我们只要先用一个并查集将第一类的边加进去，之后再跑过第二类的每一条边将它们的两个端点更新成并查集中该端点的根就可以了。至于第二个问题，注意到对于每一条边，只会有至多一次被同时丢进 $E_L$ 与 $E_R$，也因此若我们考虑整棵递归树，每一条边只会在每一层出现至多两次，所以递归传入的 $E$ 的大小总和会是 $O(m \log d)$，因为我们会需要并查集的查询根与合并的操作，因此整体复杂度会是 $O(m \alpha(n) \log d )$。

### Subtask 5

我们稍微改良子任务四的递归让它能够处理有权重的版本。现在因为有权重所以我们对于第一类的边没办法直接将它用并查集合并起来，我们现在只能将完全出现在时间区间 $[L, R]$ 内，且在这些时间点**一定会出现在最小生成树上**的边们用并查集合并起来。而找的方法很单纯：我们只需要先将所有第二类的边权假装为 $0$ 并将它们都加进并查集里，之后再照边权小到大看过每条第一类的边即可。为了方便，后续我们称第一类好边为这些一定会出现在最小生成树的边，第一类坏边为还没办法确定的。

这样做完之后就直接用相同的方法递归...，然而只有这样是不够的，因为现在我们会把第一类坏边也丢下去递归，所以前面提到的每一层至多只出现两次自然就不会成立。但注意到对于第一类坏边们我们其实只需要留下这些边所形成最小生成森林就行了，而这也可以利用并查集来完成。

很神奇的是做完上述的优化复杂度就变好了！我们现在来分析一下复杂度。不难发现我们现在只在乎第一类坏边的生成森林的边数量。现在假设第二类的边数量为 $x$，若我们把前面「假装权重为 $0$」的第二类边全部拔掉，可以发现我们的连通块数量只会增加至多 $x$，也因此当我们把所有第一类坏边都放进去后，连通块至多只会减少 $x$，也因此当我们只留下第一类坏边的生成森林时，边数量至多只会有 $x - 1$ 条。而由子任务 4 我们已经知道所有递归 function 的第二类边总数量为 $O(m \log d)$，也因此上述做法需要考虑的总边数量也会是 $O(m \log d)$。注意到我们一样会需要并查集的查询根与合并的操作，因此整体复杂度依然是 $O(m \alpha(n) \log d )$。

```cpp
#include <algorithm>
#include <iostream>
#include <numeric>
#include <vector>

struct Dsu {
  int rt[100005], sz[100005];
  std::vector<int> vec;
  Dsu() { std::iota(rt, rt + 100005, 0); }
  int find_root(int v) {
    if (rt[v] == v)
      return v;
    return rt[v] = find_root(rt[v]);
  }
  bool union_root(int u, int v) {
    u = find_root(u);
    v = find_root(v);
    if (u == v)
      return false;
    if (sz[u] > sz[v])
      std::swap(u, v);
    rt[u] = v;
    sz[v] += sz[u];
    vec.push_back(u);
    return true;
  }
  void reset() {
    for (int v : vec) {
      rt[v] = v;
      sz[v] = 1;
    }
    vec.clear();
  }
} dsu1, dsu2;

struct edge {
  int u, v, w, l, r;
  bool operator<(const edge &o) { return w < o.w; }
};

long long ans[300005];
void dfs(int l, int r, std::vector<edge> ed, int cc, long long tot_cost) {
  std::vector<edge> tmp;
  for (edge i : ed) {
    if (i.r <= l || r <= i.l)
      continue;
    tmp.push_back(i);
  }
  ed = tmp;
  dsu1.reset();
  dsu2.reset();
  for (edge i : ed) {
    if (l < i.l || i.r < r) {
      dsu1.union_root(i.u, i.v);
    }
  }
  for (edge i : ed) {
    if (dsu1.union_root(i.u, i.v)) {
      dsu2.union_root(i.u, i.v);
      tot_cost += i.w;
      cc--;
    }
  }
  dsu1.reset();
  tmp.clear();
  for (edge i : ed) {
    i.u = dsu2.find_root(i.u);
    i.v = dsu2.find_root(i.v);
    if (l < i.l || i.r < r || dsu1.union_root(i.u, i.v))
      tmp.push_back(i);
  }

  if (r - l == 1) {
    ans[l] = cc == 1 ? tot_cost : -1;
  } else {
    dfs(l, (l + r) / 2, tmp, cc, tot_cost);
    dfs((l + r) / 2, r, tmp, cc, tot_cost);
  }
}

int main() {
  std::ios::sync_with_stdio(false);
  std::cin.tie(0);
  int n, m, d;
  std::cin >> n >> m >> d;
  std::vector<edge> ed(m);
  for (int i = 0; i < m; ++i) {
    std::cin >> ed[i].u >> ed[i].v >> ed[i].w >> ed[i].l >> ed[i].r;
  }
  std::sort(begin(ed), end(ed));
  dfs(0, d, ed, n, 0);
  for (int i = 0; i < d; ++i) {
    std::cout << ans[i] << " \n"[i + 1 == d];
  }
}
```
