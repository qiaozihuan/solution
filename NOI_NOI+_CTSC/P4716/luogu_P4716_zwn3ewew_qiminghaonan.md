# 正文

树形图（Directed Spanning Tree），如果你比较喜欢大词也可称为 arborescence，是指有向图的外向生成树。最小树形图问题，就是给定边带权的有向图和一个特殊节点 $r$，求权值最小的以 $r$ 为根的树形图。本文通过将该问题转化为线性规划问题给出一个求解最小树形图的算法。

首先，指向 $r$ 的边是完全无用的，我们假设不存在这样的边，于是可以将最小树形图问题通过数学语言表示如下：给定图 $G = (V, A)$，用 $a = (u, v)$ 表示 $u$ 到 $v$ 的有向边，$c_a$ 表示边权，变量 $x_a = [a~\text{被选中}]$

$$OPT = \min \sum_{a \in A} c_ax_a$$

限制条件：

$$
\begin{aligned}
&\sum_{a \in \delta^-(S)} x_a \geq 1 \kern{3.5em}
&&\forall S \subseteq V \setminus \{r\} \\
&\sum_{a \in \delta^-(\{v\})} x_a = 1 
&&\forall v \in V \setminus \{r\} \\
&x_a \in \{0, 1\}
&&\forall a \in A
\end{aligned}
$$

其中，$\delta^-(S) = \{(u, v)\in A | u \notin S, v \in S\}$。

不难证明，某子图是可行解当且仅当它满足限制条件。

上述问题并不是线性规划问题。不过，如果假定 $c_a \geq 0$（显然若存在负权边可以将所有边权作一平移除去之）， 我们可以注意到两个性质：

- 第二条限制可以去除。根据第一条限制，选择指向一个点的边仍须不少于一条，但选多条一定不会更优，因为若某解要求选多条，说明该解有环，不优。
- 第三条限制可以放松为 $x_a \geq 0$，因为选一条边“半次”或者超过一次不会更优。（想想网络流问题，我们从来就只考虑那些每条边上流量均为整数的解，尽管可能存在同样最优，流量却不全为整数的解）

于是问题变为一个线性规划问题：

$$LP = \min \sum_{a \in A} c_ax_a$$

限制条件：

$$
\begin{aligned}
&\sum_{a \in \delta^-(S)} x_a \geq 1 \kern{3.5em}
&&\forall S \subseteq V \setminus \{r\} \\
&x_a \geq 0
&&\forall a \in A
\end{aligned}
$$

注意到这个问题的限制数量仍然是指数级的，难以直接求解。相反，我们可以通过某种巧妙方法构造一组解。那么，如何证明该解最优呢？这需要用到**互补松弛定理**。构造对偶问题：

$$LP^\prime = \max \sum_{S \subseteq V \setminus \{r\}} y_S$$

限制条件：

$$
\begin{aligned}
&\sum_{S|a \in \delta^-(S)} y_S \leq c_a \kern{3.5em}
&&\forall a \in A \\
&y_S \geq 0
&&\forall S \subseteq V \setminus \{r\}
\end{aligned}
$$

互补松弛定理表明，令 $T$ 表示原始问题的解对应的边集，则构造的一对可行解都达到最优当且仅当：

 - $y_S > 0 \implies |T \cap \delta^-(S)| = 1 $
 - $a \in T \implies \sum_{S|a \in \delta^-(S)} y_S = c_a$

算法的大致思路是：先构造一对满足第二个最优性条件的可行解，再从 $T$ 中删除一些边，以使得它满足第一个最优性条件。

算法伪代码如下：

1. 初始化 $T \leftarrow \varnothing$，所有 $y_S \leftarrow 0$。
3. 当 $T$ 中不存在 $r$ 到所有点的路径：
    1. 选择一个 $(V \setminus \{r\}, T)$ 的强连通分量 $S$ 满足 $|T \cap \delta^-(S)| = 0$ 。[N1]
    2. 增大 $y_S$ 直到某个形如 $\sum_{S|a_k \in \delta^-(S)} y_S \leq c_{a_k}$ 的约束由松变紧。[N2]
    3. $T \leftarrow T \cup \{a_k\}$。
3. 按加入顺序的倒序枚举所有 $a_k \in T$：
    1. 若 $T \leftarrow T \setminus \{a_k\}$ 后，$T$ 中仍存在 $r$ 到所有点的路径，则立刻进行此操作。
4. 返回 $T$。

[N1] 这样的强连通分量一定能选出。否则，沿某强连通分量的入边一直溯源，一定会进入环路，与强连通分量的极大性矛盾。

[N2] 若不存在这样的约束，说明原图中没有指向 $S$ 的边，算法立刻结束并返回“无解”。

首先需要证明，此算法返回的 $T$ 是一棵树形图。既然 $T$ 中存在 $r$ 到所有点的路径，只需证明所有点的入度不超过 $1$。事实上，如若不然，假设 $(u_0, v), (u_1, v), \dots, (u_k, v) \in T$（依加入次序），$(u_k, v)$ 没有被移除说明所有 $r \rightarrow u_i, i < k$ 的路径都经过 $v$，于是 $(u_i, v)$ 就是多余的，将会被移除，矛盾。

其次，不难证明此算法的运行过程中，所有限制条件和第二个最优性条件始终满足。下证第一个最优性条件同样满足：

如若不然，假设存在 $y_S > 0, |T \cap y_S| > 1$，则 $S$ 曾是强连通分量。令 $T \cap y_S = \{(u_0, v_0), (u_1, v_1), \dots, (u_k, v_k)\}$（仍依加入次序），则 $(u_0, v_0)$ 是选择 $S$ 的时候加入 $T$ 的；$(u_t, v_t)$ 加入时，$S \cup \{u_0\}$ 是某更大的强连通分量的一部分。于是，$(u_k, v_k)$ 未被删除说明此时 $r \rightarrow v_k$ 的所有简单路径都经过 $u_k$，而不经过 $u_0$。这表明，之后考虑删除 $(u_0, v_0)$ 时 $(u_0, v_0)$ 会被删除，因为存在路径 $r \overset{V \setminus \{u_0\}}{\rightarrow} v_k \overset{S}{\rightarrow} v_0$，矛盾。

话说了这么多，上述算法仍然非常抽象，怎么具体实现呢？首先注意到，对偶问题的变量虽多，但是并不需要真的保存它们的值，只需要维护所有约束还能收紧多少即可。进一步注意到，所有约束都“附着”在对应的边进入的强连通分量上，并且同步收紧，并且强连通分量是一个不断合并的过程，每次取出剩余量最小的作为答案，即可想到用可并堆（需额外支持堆中所有元素集体偏移，这个打 tag 即可）维护约束的状态。

其次，怎么确定当前要处理的强连通分量也是有讲究的。第一种思路类似于最小生成树的 Bor&#x016f;vka [N3] 算法，按照轮次进行，每轮“同时”选出所有尚未与 $r$ 连通的强连通分量并找到它们约束最紧的入边。我们惊讶地发现：这正是所谓 Tarjan 优化朱刘算法的思路，而上面的推导则恰为之提供了正确性证明。

[N3] `Bor&#x016f;vka`

第二种思路，也是我采用的思路（虽然相比之下略显笨拙），则类似于 Prim 算法，不断找到当前强连通分量的入边，直到发生两种情况之一：其一，遇到了从根可达的点，那么再去找尚不可达的点；其二，成环了，缩点之后继续找。

最后，怎么除去那些多余的边呢？其实，如果想解决模板题，并不需要知道哪些边需要被除去，这是由**强对偶定理**保证的：如果原始问题有最优解，那么对偶问题也有最优解，并且最优解的目标函数值相等。换句话说，只要把每次加上的 $y_S$ 求和就是最小树形图的边权和。

但是，如果题目要求输出方案呢？事实上，以 $r$ 为起点在 $T$ 上运行 Prim 算法，边权为这条边加入 $T$ 的时间戳，保留的边即为方案。正确性证明如下：

容易看出，这个问题中边权互不相同，故 Prim 算法得到的树唯一，记作 $T^\prime$。若按算法原始描述执行得到的答案不同于 $T^\prime$，则存在某个时刻，从 $T$ 中第一次删除了属于 $T^\prime$ 的边 $(u, v)$ 。考虑此时任一路径 $r \overset{T}{\rightarrow} v$，记它和 $r \overset{T^\prime}{\rightarrow} v$ 的最后一个除 $v$ 之外的公共点为 $w$。那么 $w \overset{T}{\rightarrow} v$ 中包含一条权值大于 $(u, v)$ 的边。但是，这条边会先于 $(u, v)$ 被考虑删除，而且删除是会成功的，因为此时 $T^\prime \subseteq T$ ，删除这条边不影响可达性，矛盾。

还应当补充一句：直接在原图上运行 Prim 算法不能得到最小树形图。反例如下：

![这是一张图](https://cdn.luogu.com.cn/upload/image_hosting/f86yo18w.png)

直观理解 Prim 算法的错误原因，大概是它缺乏“全局视野”，不知道 $1 \rightarrow 3$ 的边“必选”而将之压在堆底。

# 代码

无论是否需要输出方案，算法的时间复杂度瓶颈都在可并堆相关操作，为 $\Omicron(m \log m)$。这里给出显式构造方案的代码。

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;
int const N = 10005;
struct pairing_heap {
  int n;
  struct node {
    int val, lc, rs, tag;
  } tr[N];
  void init() {
    n = 0;
  }
  int newnode(int x = 0) {
    tr[++n] = {x, 0, 0, 0};
    return n;
  }
  void pushdown(int x) {
    tr[x].val += tr[x].tag;
    if (tr[x].lc) tr[tr[x].lc].tag += tr[x].tag;
    if (tr[x].rs) tr[tr[x].rs].tag += tr[x].tag;
    tr[x].tag = 0;
  }
  void decrease_subtree(int x, int val) {
    tr[x].tag -= val;
    pushdown(x);
  }
  int top(int x) {
    return tr[x].val;
  }
  void merge(int& x, int y) {
    if (!x || !y) {
      x += y;
      return;
    }
    if (tr[x].val > tr[y].val) swap(x, y);
    tr[y].rs = tr[x].lc;
    tr[x].lc = y;
  }
  void merge_right(int& x) {
    pushdown(x);
    pushdown(tr[x].rs);
    int y = tr[tr[x].rs].rs, z = tr[x].rs;
    tr[tr[x].rs].rs = 0;
    tr[x].rs = 0;
    merge(x, z);
    if (y) {
      merge_right(y);
      merge(x, y);
    }
  }
  void pop(int& x) {
    x = tr[x].lc;
    merge_right(x);
  }
  void insert(int& x, int val) {
    int y = newnode(val);
    merge(x, y);
  }
  bool empty(int x) {
    return x == 0;
  }
} hp;
int n, m, r, rt[N], id[N], ecnt; // id is UFDS for scc
struct edge {
  int u, v, c;
} e[N];
vector<int> scc_stk;
vector<pair<int, int>> to[N]; 
bool ok[N], in_stk[N], vst[N];
int getroot(int x) {
  return id[x] == x ? x : (id[x] = getroot(id[x]));
}
void unite(int x, int y) {
  id[getroot(y)] = getroot(x);
}
void add_edge(int x) {
  to[e[x].u].push_back({-ecnt, x});
  ecnt++;
}
int prim(int x) {
  int ans = 0;
  priority_queue<pair<int, int>> q;
  q.push({0, 0});
  e[0] = {x, x, 0};
  while (!q.empty()) {
    auto [t, i] = q.top();
    q.pop();
    if (vst[e[i].v]) continue;
    vst[e[i].v] = true;
    ans += e[i].c;
    for (const auto &t : to[e[i].v]) q.push(t);
  }
  return ans;
}
bool presolve() {
  for (int i = 1; i <= n; i++) id[i] = i;
  ok[r] = true;
  for (int i = 1; i <= n; i++) {
    if (ok[getroot(i)]) continue;
    scc_stk.push_back(i);
    in_stk[i] = true;
    while (true) {
      int cur = scc_stk.back();
      if (hp.empty(rt[cur])) return false;
      int selected_edge = rt[cur];
      int remcost = hp.top(rt[cur]);
      int nxt = getroot(e[selected_edge].u);
      hp.pop(rt[cur]);
      if (nxt == cur) continue;
      add_edge(selected_edge);
      hp.decrease_subtree(rt[cur], remcost);
      if (ok[nxt]) {
        for (auto t : scc_stk) {
          ok[t] = true;
        }
        break;
      }
      if (in_stk[nxt]) {
        while (scc_stk.back() != nxt) {
          unite(nxt, scc_stk.back());
          hp.merge(rt[nxt], rt[scc_stk.back()]);
          scc_stk.pop_back();
        }
      } else {
        scc_stk.push_back(nxt);
        in_stk[nxt] = true;
      }
    }
    scc_stk.clear();
  }
  return true;
}
int main() {
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  hp.init();
  cin >> n >> m >> r;
  for (int i = 1; i <= m; i++) {
    cin >> e[i].u >> e[i].v >> e[i].c;
    hp.insert(rt[e[i].v], e[i].c);
  }
  if (presolve()) cout << prim(r) << endl;
  else cout << "-1\n";
}
```

# 参考资料

本文的前半部分证明来自 [MIT lecture notes on the arborescence problem](https://math.mit.edu/~goemans/18433S07/arborescence.pdf) 。
