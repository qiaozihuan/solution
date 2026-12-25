好题。

先考虑不带修的情况，自然地对 $a$ 建出从高位到低位的 01-Trie，设 $f(u)$ 为在节点 $u$ 的子树中选出若干个叶子，使得两两异或不超过 $x$ 时最多能选多少个。

设节点 $u$ 对应的数有 $d$ 位，那么如果 $x$ 的前 $d$ 位不为 $0$，我们就可以把 $u$ 子树中的叶子全选上；否则，考察 $x$ 的下一位：

- 若其为 $0$，则我们要么只能在 $L_u$ 里选，要么只能在 $R_u$ 里选，递归下去计算即可；
- 若其为 $1$，则我们要么只在 $L_u$ 里选，要么只在 $R_u$ 里选，要么同时在 $L_u$ 和 $R_u$ 里选一些。

发现最后一种情况超出了状态的表达范围，于是考虑扩展状态，记 $f(u,v)$（其中 $u\ne v$，且深度相同）表示同时在 $u,v$ 子树里选出若干个叶子，使得两两异或值不超过 $x$ 时最多能选多少个。

同样的，设 $y$ 表示 $u$ 对应的数异或上 $v$ 对应的数。若 $y$ 大于 $x$ 的前 $d$ 位，我们要么就只能在 $u$ 里面选，要么就只能在 $v$ 里面选；若 $y$ 小于 $x$ 的前 $d$ 位，我们就可以全选；否则，考察 $x$ 的下一位：

- 若其为 $0$，则我们要么只在 $u$ 里或只在 $v$ 里选，要么只能同时在 $L_u,L_v$ 里选，要么只能同时在 $R_u,R_v$ 里选。
- 若其为 $1$，则只有 $L_u,R_v$ 这一对和 $R_u,L_v$ 这一对有限制，只需同时在 $L_u,R_v$ 里选出若干个叶子，再从 $R_u,L_v$ 中选出若干个叶子即可。

注意到这一递归过程只和 $u,v,x$ 有关系，并且每个 $u$ 都只有一个需要算 $f(u,v)$ 的 $v$。于是对整颗树算答案相当于跑了一遍 dfs，时间复杂度与 Trie 大小同阶。

再考虑修改，由上面的性质，修改一条链只会改变与这条链相关的 $f$ 值，这只有 $\log V$ 个，于是写一个类似记忆化的东西就行了，总时间复杂度 $\Theta((n+q)\log V)$。

一些实现上的细节：可以发现递归过程中不会出现 $y>x$ 的情况，且当 $y=x$ 且 $x$ 的下一位为 $0$ 时，由于 $u\ne v$，$x$ 的前 $d$ 位必然不为 $0$，于是我们只在 $u$ 或 $v$ 里选时可以全选。这样可以规避掉一些无用的分支。

```cpp
#include <iostream>
#include <algorithm>

using namespace std;
using ll = long long;

const int kN = 1e5 + 1, kV = 60, kS = kN * kV * 2;

struct E {
  int c[2], s, f;
  bool v;
} e[kS];
int n, q, c = 1;
ll k, a[kN];

void U(ll x, int v) {
  e[1].v = 0, e[1].s += v;
  int u = 1;
  for (int i = kV - 1; i >= 0; --i) {
    int &y = e[u].c[x >> i & 1];
    if (!y) {
      y = ++c;
    }
    e[u = y].v = 0, e[u].s += v;
  }
}
int F(int d, int x, int y) {
  if (!~d || !x || !y) {
    return e[x].s + e[y].s;
  }
  int &f = e[x].f;
  if (e[x].v && e[y].v) {
    return f;
  }
  e[x].v = e[y].v = 1;
  if (k >> d & 1) {
    if (x == y) {
      f = max({e[e[x].c[0]].s, e[e[x].c[1]].s, F(d - 1, e[x].c[0], e[x].c[1])});
    } else {
      f = F(d - 1, e[x].c[0], e[y].c[1]) + F(d - 1, e[x].c[1], e[y].c[0]);
    }
  } else {
    if (x == y) {
      f = max(F(d - 1, e[x].c[0], e[x].c[0]), F(d - 1, e[x].c[1], e[x].c[1]));
    } else {
      f = max({e[x].s, e[y].s, F(d - 1, e[x].c[0], e[y].c[0]), F(d - 1, e[x].c[1], e[y].c[1])});
    }
  }
  return f;
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n >> q >> k;
  if (!k--) {
    for (int i = 0; i <= q; ++i) {
      cout << "1\n";
    }
    return 0;
  }
  for (int i = 1; i <= n; ++i) {
    cin >> a[i];
    U(a[i], 1);
  }
  cout << F(kV - 1, 1, 1) << '\n';
  for (int i; q--; ) {
    cin >> i, U(a[i], -1), cin >> a[i], U(a[i], 1);
    cout << F(kV - 1, 1, 1) << '\n';
  }
  return 0;
}
```
