## 单根号且好写的算法

发现题解区没有单根号算法，来一发，发现直接抢下最优解。

## 约定

- 认为 $n$、$m$ 和 $q$ 同阶。
- 称度数 $<\sqrt{n}$ 的点为小点，否则为大点。
- 用 $S_{0/1/2}$ 来表示集合 $A$、$B$ 和 $C$。

## 正文

首先对边权值域分块。

对于一对集合 $S_x$ 和 $S_y$，我们维护 $\mathrm{cntS}_{x,y,s}$ 表示 $S_x$ 和 $S_y$ 之间的边，在块 $s$ 中的有多少。

这样的话，对于一次询问，就可以先枚举块，通过 $\mathrm{cntS}$ 来得到这个块中是否存在边，如果存在，那么暴力枚举这个块中的每条边，判断是否是连接两个询问的集合即可。复杂度为单次 $\mathcal{O}(\sqrt{n})$。

考虑操作：

如果操作小点，那么暴力枚举每条邻边修改即可。

如果操作大点，我们就不能暴力枚举边了。改进一下，显然只有 $\mathcal{O}(\sqrt{n})$ 个大点，我们对于每个大点 $u$，维护 $\mathrm{cntK}_{u,x,s}$ 表示 $u$ 与集合 $S_x$ 之间的边，在块 $s$ 中的个数。这样的话，直接枚举每个块并更新即可。

现在需要考虑如何维护 $\mathrm{cntK}$。这是简单的，每次操作直接暴力枚举相邻的大点，更新该点的 $\mathrm{cntK}$ 即可。

显然，两种操作都是 $\mathcal{O}(\sqrt{n})$ 的。

而空间复杂度，我们对于每个大点都维护了长为 $\mathcal{O}(\sqrt{n})$ 的数组，而一共只有 $\mathcal{O}(\sqrt{n})$ 个大点，因此综上，空间复杂度为 $\mathcal{O}(n)$。

至此，我们在 $\mathcal{O}(n\sqrt{n})$ 时间，和 $\mathcal{O}(n)$ 空间复杂度解决了此题。

## 代码

代码很好写，不足 $100$ 行。

但是发现没有判自环过了。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 7, M = 5e5 + 7, Q = 1e5 + 7;
const int B = 800;

int n, m, q;
struct Edge {
  int u, v, w;
} e[M];
vector<pair<int, int>> nxt[N];
int deg[N];

int fr[N];
int cntSetBlk[3][3][B];
int keyId[N], cntKeyBlk[B][3][B], pKey;

int bel(int x) { return (x - 1) / B + 1; }
int ed(int x) { return x * B; }
int bg(int x) { return ed(x - 1) + 1; }

void optMoveTo(int u, int t) {
  if (!keyId[u]) {
    for (auto [v, x] : nxt[u]) {
      --cntSetBlk[min(fr[u], fr[v])][max(fr[u], fr[v])][bel(x)];
      ++cntSetBlk[min(t, fr[v])][max(t, fr[v])][bel(x)];
    }
  }
  else {
    for (int x : {0, 1, 2}) for (int s = 1; s < B; ++s) {
      cntSetBlk[min(fr[u], x)][max(fr[u], x)][s] -= cntKeyBlk[keyId[u]][x][s];
      cntSetBlk[min(t, x)][max(t, x)][s] += cntKeyBlk[keyId[u]][x][s];
    }
  }
  for (auto [v, x] : nxt[u]) {
    if (keyId[v]) {
      --cntKeyBlk[keyId[v]][fr[u]][bel(x)];
      ++cntKeyBlk[keyId[v]][t][bel(x)];
    }
    else break;
  }
  fr[u] = t;
}

string queryMin(int a, int b) {
  for (int s = 1; s < B; ++s) {
    if (cntSetBlk[min(a, b)][max(a, b)][s]) {
      for (int i = bg(s); i <= ed(s); ++i)
        if (min(fr[e[i].u], fr[e[i].v]) == min(a, b) && max(fr[e[i].u], fr[e[i].v]) == max(a, b))
          return to_string(e[i].w);
      assert(0);
    }
  }
  return "No Found!";
}

int main() {
  ios::sync_with_stdio(false), cin.tie(nullptr);

  cin >> n >> m;
  for (int i = 1; i <= m; ++i) {
    cin >> e[i].u >> e[i].v >> e[i].w;
    ++deg[e[i].u], ++deg[e[i].v];
  }
  sort(e + 1, e + m + 1, [&](Edge a, Edge b) { return a.w < b.w; });
  for (int i = 1; i <= m; ++i) {
    nxt[e[i].u].emplace_back(e[i].v, i);
    nxt[e[i].v].emplace_back(e[i].u, i);
  }
  for (int i = 1; i <= m; ++i) ++cntSetBlk[0][0][bel(i)];

  for (int i = 1; i <= n; ++i) {
    if (deg[i] < B) continue;
    keyId[i] = ++pKey;
    for (auto [v, x] : nxt[i]) ++cntKeyBlk[keyId[i]][0][bel(x)];
  }

  for (int i = 1; i <= n; ++i)
    sort(nxt[i].begin(), nxt[i].end(), [&](auto x, auto y) { return deg[x.first] > deg[y.first]; });

  cin >> q;
  for (int cas = 1; cas <= q; ++cas) {
    string opt;
    cin >> opt;
    if (opt[0] == 'M') {
      int x; cin >> x;
      optMoveTo(x, opt[4] - 'A');
    }
    else {
      int a = opt[3] - 'A', b = opt[4] - 'A';
      cout << queryMin(a, b) << "\n";
    }
  }

  cout.flush();
  return 0;
}
```
