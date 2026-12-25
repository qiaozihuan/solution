由于本题有双倍经验 [AT_kupc2021_e](/problem/AT_kupc2021_e)，所以本题解中**红边**对应**想要保留的道路**，**蓝边**对应**不在保留集合中的道路**，代码是本题可以通过的代码。

## Solution

题目告诉我们红边组成了一颗树，所以我们在红边的基础上加蓝边这个角度考虑。下文中的树都是以所有红边锁构建成的树。

考虑什么情况下我们才会选择蓝边：一条蓝边 $x\rightarrow y$ 会使得树上 $x$ 到 $y$ 的路径上的所有边可能被替换。所以说树上 $x$ 到 $y$ 路径上的所有边的权值都应该小于这一条蓝边的权值。

所有的蓝边和没有被覆盖过的红边都是可以被赋予权值的，题目要求最小字典序，我们考虑使用大根堆，然后从大到小枚举权值，赋予在堆里面的编号最大的点这个权值。

现在考虑如何维护没有被覆盖过的红边，我们可以先边转点，然后考虑维护每个点被覆盖的次数。这个显然使用线段树加上树链剖分是好维护的。

然后我们现在需要找出来没有被覆盖过的红边。没有被覆盖过意味着覆盖次数为 $0$，于是我们又可以维护最小覆盖次数和对应的坐标。每次如果整棵树的最小覆盖次数为 $0$ 就可以直接找到最小坐标。

然后我们就需要在从大到小枚举权值的时候如果遇到蓝边就让这条蓝边覆盖的红边的覆盖次数减一。

每个点只会被删除一次，删除的复杂度是 $O(n\log n)$。树链剖分加上线段树是 $O(n\log^2 n)$。所以最后总复杂度是 $O(n\log^2 n)$。

具体一点的可以看看代码，自认为码风还是比较优良的。

## Code

```cpp
#include <bits/stdc++.h>

using namespace std;

const int kMaxN = 1e6 + 1;

int n, m, tot, rk[kMaxN], dep[kMaxN], fr[kMaxN], top[kMaxN], siz[kMaxN], son[kMaxN],
    dfn[kMaxN], fa[kMaxN], r[kMaxN], du[kMaxN], ans[kMaxN];
vector<int> g[kMaxN], e[kMaxN];
struct S {
  int u, v, c;
} s[kMaxN];
struct N {
  int m, d, g;

  N(int m, int d, int g) : m(m), d(d), g(g) {}
  N() { m = d = g = 0; }

  friend N operator+(N a, N b) {
    return N(min(a.m, b.m), a.m < b.m ? a.d : b.d, 0);
  }
} t[kMaxN << 2];
priority_queue<int> q;

void dfs1(int x, int fa) {
  dep[x] = dep[fa] + 1;
  ::fa[x] = fa;
  siz[x] = 1;
  for (int i : g[x]) {
    if (i != fa) {
      dfs1(i, x);
      siz[x] += siz[i];
      if (siz[i] > siz[son[x]]) {
        son[x] = i;
      }
    }
  }
}

void dfs2(int x, int t) {
  dfn[x] = ++tot;
  top[x] = t;
  rk[tot] = x;
  if (son[x]) {
    dfs2(son[x], t);
  }
  for (int i : g[x]) {
    if (i != fa[x] && i != son[x]) {
      dfs2(i, i);
    }
  }
}

int lca(int x, int y) {
  for (; top[x] != top[y]; x = fa[top[x]]) {
    if (dep[top[x]] < dep[top[y]]) {
      swap(x, y);
    }
  }
  return dep[x] < dep[y] ? y : x;
}

void B(int x, int l, int r) {
  if (l == r) {
    t[x].d = rk[l];
    return;
  }
  int m = l + r >> 1;
  B(x << 1, l, m), B(x << 1 | 1, m + 1, r);
  t[x] = t[x << 1] + t[x << 1 | 1];
}

void A(int x, int d) { t[x].m += d, t[x].g += d; }

void D(int x) {
  if (t[x].g) {
    A(x << 1, t[x].g);
    A(x << 1 | 1, t[x].g);
    t[x].g = 0;
  }
}

void M(int x, int l, int r, int a, int b, int d) {
  if (l > b || r < a) {
    return;
  }
  if (a <= l && r <= b) {
    return A(x, d);
  }
  D(x);
  int m = l + r >> 1;
  M(x << 1, l, m, a, b, d), M(x << 1 | 1, m + 1, r, a, b, d);
  t[x] = t[x << 1] + t[x << 1 | 1];
}

N Q(int x, int l, int r, int a, int b) {
  if (l > b || r < a) {
    return N(1e9, 0, 0);
  }
  if (a <= l && r <= b) {
    return t[x];
  }
  D(x);
  return Q(x << 1, l, m, a, b) + Q(x << 1 | 1, m + 1, r, a, b);
}

void modify(int x, int y, int d) {
  for (; top[x] != top[y]; x = fa[top[x]]) {
    if (dep[top[x]] < dep[top[y]]) {
      swap(x, y);
    }
    M(1, 1, n, dfn[top[x]], dfn[x], d);
  }
  if (dep[x] < dep[y]) {
    swap(x, y);
  }
  (x != y) && (M(1, 1, n, dfn[son[y]], dfn[x], d), 0);
}

void insert() {
  for (; t[1].m == 0;) {
    int x = t[1].d;
    M(1, 1, n, dfn[x], dfn[x], 1e9);
    q.push(fr[x]);
  }
}

int main() {
  cin >> n >> m;
  for (int i = 1, u, v, c; i <= m; i++) {
    cin >> u >> v, s[i] = {u, v};
  }
  for (int i = 1, x; i < n; i++) {
    cin >> x;
    s[x].c = 1;
    g[s[x].u].push_back(s[x].v);
    g[s[x].v].push_back(s[x].u);
  }
  dfs1(1, 0), dfs2(1, 1);
  B(1, 1, n);
  for (int i = 1; i <= m; i++) {
    if (s[i].c == 0) {
      modify(s[i].u, s[i].v, 1);
      q.push(i);
    } else {
      fr[dep[s[i].u] > dep[s[i].v] ? s[i].u : s[i].v] = i;
    }
  }
  for (int i = m; i >= 1; i--) {
    insert();
    int x = q.top();
    q.pop();
    ans[x] = i;
    if (!s[x].c) {
      modify(s[x].u, s[x].v, -1);
    }
  }
  for (int i = 1; i <= m; i++) {
    cout << ans[i] << " \n"[i == m];
  }
  return 0;
}
```
