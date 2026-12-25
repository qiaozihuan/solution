后缀自动机力大砖飞。

记 $A$ 串的 $p$ 前缀为 $A'$，$B$ 串的 $s$ 后缀为 $B'$。

多次询问，给定 $s, p$，求 $B'$ 的最长前缀，满足它在 $A'$ 中作为子串出现过。

很难不想到对 $A$ 和 $B$ 的反串建立广义 SAM。

容易找到 $B'$ 对应的结点，设其为 $u$。那么在 parent tree 上，$u$ 及其全部祖先恰好对应了所有 $B'$ 的前缀。我们在这条到根的链上求一些什么 $\max$。

考虑这条链上的某个点 $v$。设 $v$ 在 $A$ 串中第一次出现的位置为 $f _ v$（即 $\operatorname {endpos}$ 集合中的 $\min$，这是容易预处理的），设 $v$ 表示的所有串中最长的长度为 $g _ v$（即 $\operatorname {maxlen}$），那么 $v$ 对于答案的贡献就是 $\min(p - f _ v + 1, g _ v)$，前者保证了这个东西是 $A'$ 的子串，后者保证了这个东西是 $B'$ 的前缀。

要求 $\min(p - f _ v + 1, g _ v)$ 的 $\max$。注意到，随着深度的增加，$f _ v$ 是不减的（孩子的 $\operatorname {endpos}$ 集合被父亲包含），$g _ v$ 是增加的（parent tree 基本的性质）。于是这个形如一个上升函数和一个下降函数的 $\min$。那么它将在中间相交的位置取到 $\max$。

我们做一个倍增找到这个位置。具体地，跳到最浅的 $w$ 满足 $p - f _ w + 1 \le g _ w$，则答案一定在 $w$ 或 $w$ 的父亲上取到。

设 $\vert A \vert + \vert B \vert = n$，时间复杂度为 $O(n \Sigma + (n + q) \log n)$。

讲个笑话，一开始笔者用线段树合并求 $\operatorname {endpos}$ 集合的 $\min$，写题解的时候才发现有点奇怪。

```cpp
#include <bits/stdc++.h>
#define F(i, a, b) for(int i = (a); i <= (b); ++i)
#define dF(i, a, b) for(int i = (a); i >= (b); --i)

using namespace std;
typedef long long LL;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef pair<int, LL> pii;
const int N = 2e6 + 5;

int n, m, q; char a[N], b[N];

int cnt, las, fa[N], len[N], c[N][26];
int buc[N], id[N], ida[N], idb[N], f[N][21], val[N];
void Insert(char s) {
  int it = s - 'A', p = las, w = c[p][it];
  if (w && len[p] + 1 == len[w]) return las = w, void();
  int u = ++cnt; len[las = u] = len[p] + 1;
  while (p && !c[p][it]) c[p][it] = u, p = fa[p];
  if (!p) return fa[u] = 1, las = u, void();
  int q = c[p][it];
  if (len[p] + 1 == len[q]) return fa[u] = q, void();
  int v = (w ? u : ++cnt); F(i, 0, 25) c[v][i] = c[q][i];
  len[v] = len[p] + 1, fa[v] = fa[q], fa[q] = v; if (!w) fa[u] = v;
  while (c[p][it] == q) c[p][it] = v, p = fa[p];
}

void mian() {
  cin >> (a + 1) >> (b + 1)>> q, cnt = 1;
  n = strlen(a + 1), m = strlen(b + 1);
  las = 1; dF(i, n, 1) Insert(a[i]), ida[i] = las;
  las = 1; dF(i, m, 1) Insert(b[i]), idb[i] = las;
  F(i, 1, cnt) ++buc[len[i]];
  F(i, 1, max(n, m)) buc[i] += buc[i - 1];
  dF(i, cnt, 1) id[buc[len[i]]--] = i;
  F(i, 2, cnt) {
    int u = id[i]; f[u][0] = fa[u];
    F(j, 1, 20) f[u][j] = f[f[u][j - 1]][j - 1];
  }
  F(i, 1, cnt) val[i] = N;
  F(i, 1, n) val[ida[i]] = i;
  dF(i, cnt, 2) {
    int u = id[i], f = fa[u];
    val[f] = min(val[f], val[u]);
  }
  while (q--) {
    int p, s; cin >> p >> s;
    int u = idb[m - s + 1], ans = 0;
    dF(i, 20, 0)
      if (f[u][i] && p - val[f[u][i]] + 1 <= len[f[u][i]])
        u = f[u][i];
    ans = max(ans, min(p - val[u] + 1, len[u]));
    if (fa[u]) ans = max(ans, min(p - val[fa[u]] + 1, len[fa[u]]));
    cout << ans << " ";
  }
  F(i, 1, max(n, m)) buc[i] = 0;
  F(i, 1, cnt) {
    fa[i] = len[i] = 0;
    F(j, 0, 20) f[i][j] = 0;
    F(j, 0, 25) c[i][j] = 0;
  }
}

int main() {
  // freopen("zyq.in", "r", stdin);
  // freopen("zyq.out", "w", stdout);
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  int _; cin >> _;
  F(i, 1, _)
    cout << "Case #" << i << ": ",
    mian(), cout << "\n";
  return 0;
}
```
