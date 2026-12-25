又是一道好题，这里给出一个不同的做法，比较奇葩，仅供参考。

# 题意简述

给定一张边带权的无向图（每条边权值不同），对每个点求出以其为起点的 Prim 算法会以什么顺序向最小生成树里加边。由于答案总量过大，只要输出加边权值序列的哈希值。

# 我的思路

这道题的确不容易直接看出需要使用 Kruskal 重构树。我的想法是：先求出从点 $1$ 出发的答案，再沿着最小生成树的边转移得到相邻点的答案。

求出从点 $1$ 出发的答案很容易，只要使用堆优化的 Prim 算法即可。

然后考虑如何转移。假设要从点 $u$ 转移到点 $v$，边权为 $w$，那么，点 $u$ 出发的答案形如：$(seq_1, w, seq_2, seq_3)$，其中 $seq_3$ 的起点是 $w$ 之后第一个大于 $w$ 的元素。

不难对此给出直观解释：$seq_1$ 表示 $v$ 加入最小生成树前的答案；$seq_2$ 表示 $v$ 加入最小生成树后，经过权值小于 $w$ 的边继续扩展最小生成树的答案；$seq_3$ 是剩下的部分。

接着可以证明：点 $v$ 出发的答案就是 $(seq_2, w, seq_1, seq_3)$，因为 $seq_2$ 都是由必须经过 $u \rightarrow v$ 才能到达的边组成的——否则，这条边就会先于 $u \rightarrow v$ 加入最小生成树。

那么，如何找到 $seq_2$ 和 $seq_3$ 的分界点呢？建出答案序列的笛卡尔树（大根），则由其性质，$w$ 的左右儿子的中序遍历分别为 $seq_1$ 与 $seq_2$，而转移过程相当于交换左右儿子。

最后，怎么输出答案呢？这就呼之欲出了：因为笛卡尔树的深度可能是 $\Theta(n)$，暴力上传更新答案并不可行，可以使用平衡树维护序列的技巧。这里用 Splay 是比较方便的。

等等，Kruskal 重构树在哪里？奇妙的点在于：Prim 算法加入最小生成树的点和边组成的序列的笛卡尔树（简称“Prim 笛卡尔树”），正好是一棵 Kruskal 重构树！（因为没有点权，规定所有点权为负无穷）

这个点我没有看到网上任何相关资料，所以讲的详细一点。以如下一棵最小生成树为例：

![这是一棵最小生成树](https://cdn.luogu.com.cn/upload/image_hosting/psz5a208.png)

可以构造出它的一棵 Kruskal 重构树（带星号的结点表示原图中的边）是：

![这是一棵 Kruskal 重构树](https://cdn.luogu.com.cn/upload/image_hosting/htoooqcj.png)

它的中序遍历是：

$$(1, 1^*, 2, 3^*, 4, 2^*, 3, 7^*, 5, 5^*, 7, 4^*, 8, 6^*, 9, 8^*, 6)$$

这恰好是在原图上运行 Prim 算法时，向最小生成树中加入点和边的顺序。同时，这棵树还满足大根堆的性质，因此它是上述序列的笛卡尔树。

一般的结论可以通过数学归纳法证明：

1. 当图只包含一个点时，显然成立。
2. 若图包含超过一个点，考虑最小生成树中权值最大的边，它是笛卡尔树的根，也是 Kruskal 重构树的根。它将最小生成树分成两个子图，这两个子图对应构造 Kruskal 重构树时，这条边对应结点的两棵子树；也对应 Prim 算法中，从加入起点到加入这条边的子序列，以及加入这条边之后的子序列；因此也对应在第一个子图中，从起点出发运行Prim 算法得到的序列，与第二个子图中，以这条边联结的点为起点运行 Prim 算法得到的序列。根据归纳假设，这表明这张图的 Prim 笛卡尔树也是一棵 Kruskal 重构树。

注意：一张边权不重复的图， Prim 笛卡尔树有 $n$ 种，但它们都是唯一的一棵（不区分左右儿子的）Kruskal 重构树为每个结点固定左右儿子产生的。

那么，能否先建出 Kruskal 重构树，再确定左右儿子以得到 Prim 笛卡尔树呢？答案是肯定的。可以证明：在最小生成树上从 Prim 算法的起点开始 DFS 得到 DFS 序，那么 Kruskal 重构树中任一结点的左子树内的原图结点的最小 DFS 序一定小于右子树，因为：

1. Kruskal 重构树的每棵子树都代表最小生成树的一个连通子图；
2. Kruskal 重构树的非叶子结点的两棵子树是两个相连的连通子图；
3. 相连之处的两个结点中，总有一个是另一个的父亲；
4. 后者是它所在的连通子图的 LCA，也是该连通子图中 DFS 序最小的结点；
5. 而前者的 DFS 序小于后者，故前者所在连通子图的最小 DFS 序也小于后者；
6. 最后，Prim 算法必然先访问前者再访问后者，故前者处于左子树，而后者处于右子树。

# 具体实现

根据上述分析可以看出，这个思路有两种实现方法：其一是先用堆优化 Prim 算法求出答案序列，再建立笛卡尔树；其二是先建立 Kruskal 重构树，再确定左右儿子。两种实现都可通过本题，这里贴出第一种实现的代码，因为堆优化 Prim 实在是太少见了，平时完全没有用武之地，是时候让它出场一次了……

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;
using ll = long long;
ll const M = 1e9 + 7, INVTEN = 7e8 + 5;
int const N = 4e5 + 5;
int n, m, rt;
ll ans[N], powten[N];
vector<pair<int, int>> son[N], e[N];
bool vst[N];
struct cartesian {
  int ch[2], sz;
} cart[N];
struct node {
  int pa, ch[2], val, sz;
  ll tot;
} tr[N];
bool dir(int x) {
  return x == tr[tr[x].pa].ch[1];
}
void pull_up(int x) {
  tr[x].sz = tr[tr[x].ch[0]].sz + tr[tr[x].ch[1]].sz + 1;
  tr[x].tot = ((tr[tr[x].ch[0]].tot * 10 + tr[x].val) % M * powten[tr[tr[x].ch[1]].sz] + tr[tr[x].ch[1]].tot) % M;
}
void rotate_up(int x) {
  int y = tr[x].pa;
  int z = tr[y].pa;
  bool r = dir(x);
  tr[y].ch[r] = tr[x].ch[!r];
  tr[x].ch[!r] = y;
  if (z) tr[z].ch[dir(y)] = x;
  if (tr[y].ch[r]) tr[tr[y].ch[r]].pa = y;
  tr[y].pa = x;
  tr[x].pa = z;
  pull_up(y);
  pull_up(x);
}
void splay(int &x, int dn) {
  int p = tr[x].pa;
  for (int up; (up = tr[dn].pa) != p; rotate_up(dn)) {
    if (tr[up].pa != p) {
      rotate_up(dir(up) == dir(dn) ? up : dn);
    }
  }
  x = dn;
}
void loc(int &x, int k) {
  int cur = x;
  while (tr[tr[cur].ch[0]].sz != k - 1) {
    if (tr[tr[cur].ch[0]].sz >= k) {
      cur = tr[cur].ch[0];
    } else {
      k -= tr[tr[cur].ch[0]].sz + 1;
      cur = tr[cur].ch[1];
    }
  }
  splay(x, cur);
}
void prim(int start) {
  vector<int> stk;
  struct modif {
    int from, to, w;
    bool operator < (const modif &x) const {
      return w > x.w;
    };
  };
  priority_queue<modif> pq;
  pq.push({0, start, 0});
  while (!pq.empty()) {
    auto [p, x, w] = pq.top();
    pq.pop();
    if (vst[x]) continue;
    vst[x] = true;
    if (p) {
      son[p].push_back({x, w});
      int lst = 0;
      while (!stk.empty() && tr[stk.back()].val < w) {
        lst = stk.back();
        stk.pop_back();
        pull_up(lst);
        cart[lst].sz = tr[lst].sz;
      }
      if (lst) {
        cart[w].ch[0] = tr[w].ch[0] = lst;
        tr[lst].pa = w;
      }
      if (!stk.empty()) {
        cart[stk.back()].ch[1] = tr[stk.back()].ch[1] = w;
        tr[w].pa = stk.back();
      }
      stk.push_back(w);
      tr[w].val = w;
    }
    for (auto [t, w2] : e[x]) {
      if (!vst[t]) pq.push({x, t, w2});
    }
  }
  int lst = stk[0];
  while (!stk.empty()) {
    pull_up(stk.back());
    cart[stk.back()].sz = tr[stk.back()].sz;
    stk.pop_back();
  }
  rt = m + 1; // sentry node at end of sequence
  tr[rt].ch[0] = lst;
  tr[lst].pa = rt;
  pull_up(rt);
}
void dfs(int x) {
  ans[x] = tr[rt].tot * INVTEN % M;
  for (auto [t, w] : son[x]) {
    loc(rt, cart[w].sz + 1);
    loc(tr[rt].ch[0], cart[cart[w].ch[0]].sz + 1);
    swap(tr[tr[rt].ch[0]].ch[0], tr[tr[rt].ch[0]].ch[1]);
    splay(rt, tr[rt].ch[0]);
    dfs(t);
    loc(rt, cart[w].sz + 1);
    loc(tr[rt].ch[0], cart[cart[w].ch[1]].sz + 1);
    swap(tr[tr[rt].ch[0]].ch[0], tr[tr[rt].ch[0]].ch[1]);
    splay(rt, tr[rt].ch[0]);
  }
}
int main() {
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin >> n >> m;
  for (int i = 1, u, v; i <= m; i++) {
    cin >> u >> v;
    e[u].push_back({v, i});
    e[v].push_back({u, i});
  }
  powten[0] = 1;
  for (int i = 1; i <= n; i++) powten[i] = powten[i - 1] * 10 % M;
  prim(1);
  dfs(1);
  for (int i = 1; i <= n; i++) cout << ans[i] << '\n';
}
```
