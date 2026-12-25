# [Ynoi2010] Fusion tree 题解

题意：给你一棵点带权的无根树，你需要支持以下操作：

1. 给一个点的所有邻居的权值加一（以下称该操作为邻居加）；
2. 单点修改；
3. 查询一个点的所有邻居的权值的异或和（以下称该操作为查询邻居异或和）。

令 $1$ 为根，对于一次对 $x$ 的邻居加操作，我们可以直接修改 $x$ 的父亲，并对 $x$ 的儿子打上加法 tag，这样我们就做到了维护每一个点的值。

考虑如何查询 $x$ 的邻居异或和，我们可以用一棵 01-trie 来维护 $x$ 的儿子的权值，那么我们需要支持以下操作：插入、删除、全局异或和、全局加 $1$。

前三个操作都很好做，对于第四个操作，注意到如果我们从低位到高位建 01-trie 的话，加 $1$ 就会有很好的性质：它总是将当前节点的 $0$ 子树和 $1$ 子树交换，然后给新的 $0$ 子树里的点加 $1$。由于树高是 $\mathcal{O}(\log V)$ 的，所以全局加 $1$ 的时间复杂度是 $\mathcal{O}(\log V)$ 的。

那么我们现在已经能维护 $x$ 的儿子的异或和了，直接把 $x$ 的父亲也加进去就行了。

总时间复杂度 $\mathcal{O}(n+m\log V)$。

```cpp
#include <iostream>
#include <vector>

using namespace std;

const int kN = 5e5 + 1, kV = 2e5 + 1, kL = 18;

struct E {
  int c[2], s, x;
} t[kN * kL];
int n, q, a[kN], ta[kN], f[kN], rt[kN], c;
vector<int> e[kN];

void D(int x, int _f) {
  f[x] = _f;
  for (int i : e[x]) {
    if (i != _f) {
      D(i, x);
    }
  }
}
void Pu(int x) {
  E &p = t[x], &l = t[p.c[0]], &r = t[p.c[1]];
  p.x = ((l.x ^ r.x) << 1) ^ (r.s & 1);
  p.s = l.s + r.s;
}
void I(int &r, int v, int cv) {
  static int s[kL], tp = 0;
  if (!r) {
    r = ++c;
  }
  int x = r;
  for (int i = 0; i < kL; ++i) {
    s[tp++] = x;
    int &y = t[x].c[v >> i & 1];
    if (!y) {
      y = ++c;
    }
    x = y;
  }
  t[x].s += cv;
  for (; tp; Pu(s[--tp])) {
  }
}
void A(int x) {
  if (!x) {
    return;
  }
  swap(t[x].c[0], t[x].c[1]);
  A(t[x].c[0]);
  Pu(x);
}
int G(int i) { return a[i] + ta[f[i]]; }
void A(int x, int v) {
  if (x > 1) {
    I(rt[f[x]], G(x), -1);
  }
  a[x] += v;
  if (x > 1) {
    I(rt[f[x]], G(x), 1);
  }
}

int main() {
  ios_base::sync_with_stdio(0), cin.tie(0);
  cin >> n >> q;
  for (int i = 1, x, y; i < n; ++i) {
    cin >> x >> y;
    e[x].push_back(y), e[y].push_back(x);
  }
  D(1, 0);
  for (int i = 1; i <= n; ++i) {
    cin >> a[i];
  }
  for (int i = 2; i <= n; ++i) {
    I(rt[f[i]], a[i], 1);
  }
  for (int o, x, v; q--;) {
    cin >> o >> x;
    if (o == 1) {
      ++ta[x];
      if (x > 1) {
        A(f[x], 1);
      }
      A(rt[x]);
    } else if (o == 2) {
      cin >> v;
      A(x, -v);
    } else {
      cout << (t[rt[x]].x ^ G(f[x])) << '\n';
    }
  }
  return 0;
}
```
