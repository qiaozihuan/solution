## 杂言

为什么 COI 也有这种题。

## 约定

- 约定 $n$ 表示图的大小。
- $G=(V,E)$ 表示图，$V$ 为点集，$E$ 为边集。
- 单色路径指经过的边颜色均相同的路径。
- 竞赛图表示一张有向图，满足：1. 每对 $(u,v)$ 满足 $1\le u<v\le n$，要么存在边 $(u,v)$，要么存在 $(v,u)$；2. 没有自环。
- 对于一个点 $u$，如果其能够通过单色路径走到图上任何一个点，那么称其为**单色王点**（下文简称王点）。

## 题意简述

给定一个竞赛图，找出最小的 $K$，使得存在一种将边染为 $[1\dots K]$ 中颜色的方案，满足不存在王点。

## 观察

首先我们发现一件事：样例没有 $K=2$，这是不是意味着答案一定不能为 $2$？

实际上这是经典的定理，下面给出一种证明。

## Part1

- **引理 1**：任意一张竞赛图，将边染为两种颜色之一，一定存在王点。

考虑归纳证明，$n\le 2$ 显然。

现在我们希望证明点数为 $n$ 的图有王点，假设所有点数 $\le n-1$ 的图都有王点，考虑反证，假设图 $G$ 不存在王点。

对于一个点 $x$，设 $G(x)$ 表示将 $x$ 删除后的图，由归纳假设，$G(x)$ 一定存在王点，任取一个，设为 $f(x)$。

考察 $x$ 和 $f(x)$ 之间的连边，如果有 $(f(x),x)\in E$，那么 $f(x)$ 能够通过同色路径到达除 $x$ 以外的任何点，现在又有直接指向 $x$ 的边，那么 $f(x)$ 为 $G$ 的王点，矛盾。

因此 $x$ 和 $f(x)$ 之间边的方向一定是 $x\to f(x)$。

首先有 $x\neq f(x)$，那么可以找到一串点 $x_1,x_2,\dots,x_k$，满足 $f(x_i)=x_{i+1}(1\le i<k)$，且 $f(x_k)=x_1$。值得注意的是，这 $k$ 个点在 $G$ 中构成一个环。

考察这个环上边的颜色，如果全部相同，那么 $f(x_1)$ 能够顺着环走到 $x_1$，因此 $f(x_1)$ 为王点，矛盾。

因此环上边的颜色种类一定不为 $1$。

同时，环长 $k$ 肯定 $\ge3$，显然。

于是一定能够找到三个点 $x_i,x_{i+1},x_{i+2}$，满足 $x_i\to x_{i+1}$ 和 $x_{i+1}\to x_{i+2}$ 颜色不同。为了方便，就设这三个点为 $x_1,x_2,x_3$。

不妨 $x_1\to x_2$ 颜色为 $\mathtt{R}$，$x_2\to x_3$ 颜色为 $\mathtt{B}$。

由于 $x_3$ 是 $G(x_2)$ 的王点，且 $x_1\in G(x_2)$，那么存在路径单色路径 $P$ 从 $x_3$ 到 $x_1$，分讨 $P$ 的颜色：

1. 如果 $P$ 颜色为 $\mathtt{R}$，那么显然 $x_3$ 能从 $x_1$ 继续走到 $x_2$，即 $x_3\overset{\mathtt{R}}{\rightsquigarrow}x_1\overset{\mathtt{R}}\rightsquigarrow x_2$，因此 $x_3$ 为王点，矛盾。
2. 否则，$P$ 的颜色为 $\mathtt{B}$，那么有 $x_2\overset{\mathtt{B}}\rightsquigarrow x_3\overset{\mathtt{B}}\rightsquigarrow x_1$，因此 $x_2$ 又变成了王点，矛盾。

综上，假设不成立，于是图 $G$ 存在王点。

## 一个猜测

既然我们费了这么大的力气来证明 $K=2$ 无解，那么是不是最优解就是 $K=3$！！！

## Part2

一些竞赛图的基本结论。

- **引理 2**：将一张竞赛图缩 SCC，得到的 SCC 之间的 DAG 是一条链和若干前向边，即拓扑序唯一。

  易证。

- **引理 3**：一张竞赛图一定存在哈密顿路径。

  给出构造性证明：

  挨个加点，维护 $1\sim i$ 的点构成的路径 $p_1,p_2,\dots,p_i$，考虑新加入点 $i+1$：

  - 如果有边 $p_i\to i+1$，那么将 $i+1$ 放在末尾。
  - 否则，如果有边 $i+1\to p_1$，那么将 $i+1$ 放在末尾。
  - 否则，有边 $p_1\to i+1$ 和边 $i+1\to p_i$，那么一定能够找到 $p_{j-1}$ 和 $p_j$，满足存在 $p_{j-1}\to i+1$ 和 $i+1\to p_j$，将 $i+1$ 插入到它们之间即可。

- **引理 4**：一张强连通竞赛图一定存在哈密顿回路。

  依旧给出构造性证明。

  考虑先得到一条哈密顿路径，然后沿着哈密顿路径加点。以下标号按照哈密顿路径标号。

  假设加了前 $i$ 个点，不断维护一个环 $l_1,l_2,\dots,l_k$，和一条路径 $k+1,k+2,\dots,i$，同时需要保证环上的每个点均向链上的每个点有边。

  新加入点 $i+1$，由于是按照哈密顿路的顺序，因此有链尾 $i$ 指向 $i+1$。

  如果环上每个 $l_j$，都 $l_j\to i+1$，那么将 $i+1$ 插入到链尾。

  否则，一定能找到 $l_j$ 满足 $i+1\to l_j$，且 $l_{j-1}\to k+1$，此时可以将整条链插入到环中。

  注意需要特判如果此时链空了。

  执行到最后，一定链空，否则与强连通性矛盾。

至此，我们在 $\mathcal{O}(n^2)$ 的时间内找到了一个强连通竞赛图的环。

## Part3

考虑一个原题的特殊情况：整张图图强连通。

找出一个哈密顿回路，设为 $p_1,p_2,\dots,p_n$，做如下约定：

- 称前向边为 $p_i\to p_j$，满足 $i<j$。
- 后向边同理。

如下构造：

- 将 $p_1$ 的出边染为颜色 $1$。
- 将所有后向边染为颜色 $2$。
- 剩余边染为颜色 $3$。

考虑一个点 $p_i(i\ge2)$，一定不能通过同色路径到达 $p_{i-1}$，因为其至少使用一条后向边（颜色为 $2$），但是不能直接到达 $p_{i-1}$，因此又需要使用前向边（颜色不为 $2$），于是不为王点。

而对于 $p_1$，从 $p_1$ 出发的路径一定用了颜色 $1$，但是到达 $p_n$ 的路径都以颜色 $3$ 结尾，因此 $p_1$ 也不是王点。

综上，我们的构造合法。于是强连通的情况 $K=3$。

## Part4

那么正解就显然了。

考虑找出 SCC 的 DAG 上第一个 SCC，分讨其大小：

- 如果该 SCC 大小为 $1$，那么后面每个 SCC 都没有向它的连边，因此它向后面每个点有连边，因此该点为王点。
- 否则，可以构造使得第一个 SCC 不存在王点，同时其余 SCC 的点中，没有点可以到达所有点，于是整张图没有王点。

那么次题结！！！

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;

#ifdef CPH
#define debug(...) fprintf(stderr, __VA_ARGS__)
#else
#define debug(...)
#endif

#define vec vector

const int N = 1007;

struct Graph {
  int n;
  vec<int> nxt[N];
  int mat[N][N];
} G;

pair<vec<int>, int> Tarjan() {
  vec<int> scc(G.n + 1);
  int pscc = 0;
  vec<int> stk, vis(G.n + 1), dfn(G.n + 1), low(G.n + 1);
  int pdfn = 0;

  auto DFS = [&](auto &self, int u) -> void {
    dfn[u] = low[u] = ++pdfn;
    stk.emplace_back(u), vis[u] = 1;
    for (int v : G.nxt[u]) {
      if (!dfn[v]) self(self, v), low[u] = min(low[u], low[v]);
      else if (vis[v]) low[u] = min(low[u], dfn[v]);
    }
    if (low[u] == dfn[u]) {
      ++pscc;
      while (vis[u]) {
        int x = stk.back();
        stk.pop_back();
        vis[x] = 0;
        scc[x] = pscc;
      }
    }
  };

  for (int i = 1; i <= G.n; ++i) if (!dfn[i]) DFS(DFS, i);
  return {scc, pscc};
}

int findSt(const vec<int> &scc, int pscc) {
  vec<int> ord, deg(pscc + 1);
  for (int u = 1; u <= G.n; ++u)
    for (int v : G.nxt[u]) if (scc[u] != scc[v])
      ++deg[scc[v]];
  for (int i = 1; i <= pscc; ++i) if (!deg[i]) return i;
  assert(0);
}

vec<int> HamiltonPath(const vec<int> &nodes) {
  vec<int> p({nodes[0]});
  for (int i = 1; i < nodes.size(); ++i) {
    int x = nodes[i];
    if (G.mat[p.back()][x]) p.emplace_back(x);
    else if (G.mat[x][p.front()]) p.insert(p.begin(), x);
    else {
      for (int j = 1; j < p.size(); ++j) {
        if (G.mat[p[j - 1]][x] && G.mat[x][p[j]]) {
          p.insert(p.begin() + j, x);
          break;
        }
      }
    }
  }
  return p;
}

vec<int> HamiltonLoop(const vec<int> &nodes) {
  auto p = HamiltonPath(nodes);
  vec<int> loop, path;
  if (G.mat[p[0]][p[1]]) loop = {p[0]}, path = {p[1]};
  else loop = {p[1]}, path = {p[0]};
  for (int i = 2; i < p.size(); ++i) {
    int x = p[i];
    int flag = 1;
    for (int y : loop) flag &= G.mat[y][x];
    path.emplace_back(x);
    if (!flag) {
      for (int j = 0; j < loop.size(); ++j) {
        int pre = (j + loop.size() - 1) % loop.size();
        if (G.mat[loop[pre]][path[0]] && G.mat[x][loop[j]]) {
          loop.insert(loop.begin() + j, path.begin(), path.end());
          path.clear();
          break;
        }
      }
      assert(path.empty());
    }
  }
  assert(path.empty());
  return loop;
}

int main() {
  ios::sync_with_stdio(false), cin.tie(nullptr);

  cin >> G.n;
  for (int i = 1; i <= G.n; ++i)
    for (int j = 1; j <= G.n; ++j) {
      int x;
      cin >> x;
      G.mat[i][j] = x;
      if (x) G.nxt[i].emplace_back(j);
    }

  auto [scc, pscc] = Tarjan();
  vec<int> sz(pscc + 1);
  for (int i = 1; i <= G.n; ++i) ++sz[scc[i]];
  int st = findSt(scc, pscc);

  if (sz[st] == 1) cout << "-1\n";
  else {
    cout << "3\n";
    vec<int> nodes;
    for (int i = 1; i <= G.n; ++i) if (scc[i] == st) nodes.emplace_back(i);
    auto hamL = HamiltonLoop(nodes);
    vec<vec<int>> ans(G.n + 1, vec<int>(G.n + 1));
    vec<int> rk(G.n + 1);
    for (int i = 0; i < hamL.size(); ++i) rk[hamL[i]] = i;
    for (int v : G.nxt[hamL[0]]) ans[hamL[0]][v] = 1;
    for (int u : nodes) if (u != hamL[0])
      for (int v : G.nxt[u]) if (scc[u] == scc[v])
        if (rk[u] < rk[v]) ans[u][v] = 3;
        else ans[u][v] = 2;
    for (int u = 1; u <= G.n; ++u)
      for (int v : G.nxt[u]) if (scc[u] != st || scc[v] != st)
        ans[u][v] = 1;
    for (int i = 1; i <= G.n; ++i)
      for (int j = 1; j <= G.n; ++j)
        cout << ans[i][j] << " \n"[j == G.n];
  }

  cout.flush();
  return 0;
}

```

## 总结

什么神秘题。
