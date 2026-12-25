# [P9701 [GDCPC 2023] Classic Problem](https://www.luogu.com.cn/problem/P9701)

补充 Kruskal 做法的证明。  
另：工单区 Hack 数据怎么不满足 $u_i < v_i$？

## 题目描述

有一个 $n$ 点无向完全图，初始 $(u, v)$ 边权为 $|u - v|$，但是 $(u_i, v_i)$ 边权被替换为 $w_i$，求最小生成树。

$1\leq n\leq 10^9, 1\leq m\leq 10^5$。

## 解法说明

记输入边集为 $E_{input}$。

模拟 Kruskal，先加边权为 $0$ 的边，再加边权为 $1$ 的边，发现原图中的链最多被挖掉 $m$ 段，缩点后点集大小 $|V| = \Theta(m)$。

不幸的是，此时边集大小还是 $\Theta(m^2)$ 的。  
猜测应对所有输入的边 $(u, v)$，保留未被修改的边 $\{(u - 1, v), (u - 1, v + 1), (u, v + 1)\}$。这是对的，证明如下： 

称邻边被修改过的点为关键点。  
考虑两个相邻的关键点形成的整段：
  - 若两者原先不相邻，或者两者原先相邻但没有连边，则我们已将该段连接成同一个连通块；
  - 否则，将两者看为两个独立段。

则只需讨论两段 $[a, b], [c, d] (b < c)$ 之间的最优边，显然是 $\{(b - 1, c), {\color{red}(b - 1, c + 1)}, (b, c), (b, c + 1)\}$ 四者其一。注意 $a + 1 = b \land c + 1 = d$ 时红色部分也应考虑。

分类讨论：  
- 若 $(b, c)$ 被替换，其余三者已被上述策略加入；
- 若 $(b, c)$ 未被替换，它就是所求答案。
  - 考虑 $\forall x \in (b, c), |x - b| + |c - x| = |c - b|$，因此，若 $\exist x \in (b, c), \{(b, x), (x, c)\} \cap E_{input} = \varnothing$，边 $(b, c)$ 不优；
  - 否则若 $\{(b, c - 1), (b + 1, c - 1), (b + 1, c)\} \cap E_{input} \neq \varnothing$，边 $(b, c)$ 已被上述策略加入；
  - 否则上一个讨论中，三条边先于边 $(b, c)$ 加入，边 $(b, c)$ 不优。

此时边集大小 $|E| = \Theta(m)$，时间复杂度为 $\Theta(m\log m)$，可以通过本题。

## 代码实现

```cpp line-numbers
#include <bits/stdc++.h>

using std::cin;
using std::cout;

using ll = long long;

constexpr int M = 2e5 + 5;

struct Regrize {
  int size() const { return (int)data.size(); }
  void clear() { data.clear(); }
  void insert(int v) { data.push_back(v); }

  void reduce() {
    std::sort(data.begin(), data.end());
    data.erase(std::unique(data.begin(), data.end()), data.end());
  }

  int operator()(int v) const {
    return std::lower_bound(data.begin(), data.end(), v) - data.begin() + 1;
  }

  int operator[](int x) const { return data[x - 1]; }

  std::vector<int> data;
} reg;

struct DSU {
  void init(int n) {
    std::iota(f + 1, f + n + 1, 1);
    std::fill(s + 1, s + n + 1, 1);
  }

  int find(int u) { return u == f[u] ? u : f[u] = find(f[u]); }

  bool merge(int u, int v) {
    u = find(u);
    v = find(v);
    if (u == v) return false;
    if (s[u] < s[v]) std::swap(u, v);
    s[u] += s[v];
    f[v] = u;
    return true;
  }

  int f[M], s[M];
} dsu;

std::map<std::pair<int, int>, bool> exist;

struct Eg {
  void get() {
    cin >> u >> v >> w;
    reg.insert(u);
    reg.insert(v);
    exist[{u, v}] = true;
  }

  int u, v, w;
} e[M * 4];

bool operator<(Eg l, Eg r) { return l.w < r.w; }

int T, n, m, m_;
bool dcon[M];
ll ans;

void try_add(int u, int v) {
  if (1 <= u && u != v && v <= n && !exist[{u, v}]) {
    e[++m_] = {u, v, v - u};
    exist[{u, v}] = true;
  }
}

int main() {
  cin.tie(nullptr)->sync_with_stdio(false);
  cin >> T;
  while (T--) {
    cin >> n >> m;
    ans = 0;
    reg.clear();
    exist.clear();
    reg.insert(1);
    reg.insert(n);
    for (int i = 1; i <= m; ++i) e[i].get();
    reg.reduce();
    std::fill(dcon + 1, dcon + reg.size() + 1, false);
    dsu.init(reg.size());
    for (int i = 1; i <= m; ++i) {
      auto &u = e[i].u, &v = e[i].v;
      if (u + 1 == v) dcon[reg(u)] = true;
      if (!e[i].w) dsu.merge(reg(u), reg(v));
    }
    for (int i = 1; i < reg.size(); ++i)
      if (!dcon[i]) ans += reg[i + 1] - reg[i] - !dsu.merge(i, i + 1);
    m_ = m;
    for (int i = 1; i <= m; ++i) {
      auto u = e[i].u, v = e[i].v;
      try_add(u - 1, v);
      try_add(u - 1, v + 1);
      try_add(u, v + 1);
    }
    std::sort(e + 1, e + (m = m_) + 1);
    for (int i = 1; i <= m; ++i)
      if (dsu.merge(reg(e[i].u), reg(e[i].v))) ans += e[i].w;
    cout << ans << '\n';
  }
}
```
