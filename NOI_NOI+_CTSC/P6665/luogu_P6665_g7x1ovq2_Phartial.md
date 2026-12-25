# [清华集训2016] Alice 和 Bob 又在玩游戏 题解

首先一个森林的 SG 值等于内部所有连通块的 SG 值的异或和。于是我们只需要考虑一棵有根树的情况。

考虑对这棵有根树的所有以 $x$ 为根的子树维护这样一个集合 $S_x$：选择该子树内的任意一个点 $y$ 并删掉其祖先后的所有局面。则这棵子树的 SG 值就是该集合内元素的 SG 值的 mex。考虑维护这个集合。

对 $x$ 的所有儿子 $y_1,y_2,\cdots,y_k$，如果我们选的是以 $y_i$ 为根的子树内的点进行操作，则操作后的局面形如：$x$ 被删除，除了 $y_i$ 的其他儿子变成一棵独立的树，而以 $y_i$ 为根的子树变成了其在一次操作后的局面（即 $S_{y_i}$ 的某个元素）。因此新的集合 $S_x$ 形如：

$$
S_x=\{\sum_{i=1}^kT_{y_i}\}\cup\bigcup_{i=1}^k\{x+\sum_{j\ne i}T_{y_j}\mid x\in S_{y_i}\}
$$

其中 $T_u$ 表示以 $u$ 为根的子树，加法表示将两个森林（或树）并到一个森林中。

则为了维护 SG 值，我们需要支持以下操作：插入一个数，全局异或一个数，查询 mex，合并两个集合。这可以通过 01-Trie 实现，额外维护每个结点的深度即可做到全局异或（打 tag，根据 tag 值和深度决定左右儿子要不要交换即可），而 mex 可以通过维护子树大小实现，01-Trie 合并与线段树合并是一样的。时间复杂度 $\mathcal{O}(n\log n)$。

```cpp
#include <iostream>
#include <vector>

using namespace std;

const int kN = 1e5 + 1, kL = 16;

struct E {
  int c[2], d, s, t;
} t[kN * kL];
int tt, n, m, rt[kN], c, sg[kN];
vector<int> e[kN];

void Pu(int x) {
  t[x].s = t[t[x].c[0]].s + t[t[x].c[1]].s + (t[x].d == -1);
}
void Px(int x, int v) {
  if (v >> t[x].d & 1) {
    swap(t[x].c[0], t[x].c[1]);
  }
  t[x].t ^= v;
}
void Pd(int x) {
  for (int o = 0; o < 2; ++o) {
    if (t[x].c[o]) {
      Px(t[x].c[o], t[x].t);
    }
  }
  t[x].t = 0;
}
int N(int &x) {
  if (!x) {
    x = ++c, t[x].c[0] = t[x].c[1] = t[x].s = t[x].d = t[x].t = 0;
  }
  return x;
}
void I(int &r, int v) {
  static int s[kL];
  int x = N(r);
  for (int i = kL - 1; i >= 0; --i) {
    Pd(x), t[x].d = i;
    s[i] = x;
    x = N(t[x].c[v >> i & 1]);
  }
  ++t[x].s, t[x].d = -1;
  for (int i = 0; i < kL; ++i) {
    Pu(s[i]);
  }
}
int M(int x) {
  int s = 0;
  for (int i = kL - 1; i >= 0; --i) {
    Pd(x);
    if (t[t[x].c[0]].s == (1 << i)) {
      s |= 1 << i, x = t[x].c[1];
    } else {
      x = t[x].c[0];
    }
  }
  return s;
}
int M(int x, int y) {
  if (!x || !y) {
    return x | y;
  }
  Pd(x), Pd(y);
  for (int o = 0; o < 2; ++o) {
    t[x].c[o] = M(t[x].c[o], t[y].c[o]);
  }
  Pu(x);
  return x;
}
void D(int x, int _f) {
  int s = 0;
  for (int i : e[x]) {
    if (i != _f) {
      D(i, x);
      s ^= sg[i];
    }
  }
  for (int i : e[x]) {
    if (i != _f) {
      Px(rt[i], s ^ sg[i]);
      rt[x] = M(rt[x], rt[i]);
    }
  }
  I(rt[x], s);
  sg[x] = M(rt[x]);
}

int main() {
  ios_base::sync_with_stdio(0), cin.tie(0);
  for (cin >> tt; tt--;) {
    cin >> n >> m;
    for (int i = 1; i <= n; ++i) {
      e[i].clear();
      rt[i] = 0;
    }
    c = 0;
    for (int i = 1, x, y; i <= m; ++i) {
      cin >> x >> y;
      e[x].push_back(y), e[y].push_back(x);
    }
    int ans = 0;
    for (int i = 1; i <= n; ++i) {
      if (!rt[i]) {
        D(i, 0);
        ans ^= sg[i];
      }
    }
    cout << (ans ? "Alice" : "Bob") << '\n';
  }
  return 0;
}
```
