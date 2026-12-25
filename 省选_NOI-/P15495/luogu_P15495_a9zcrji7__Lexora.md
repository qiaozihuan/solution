难点在于第一步。

首先，你容易想到我们计算将 $n$ 个放在一个柱子上的圆盘转移到另一个柱子上的最小步数是 $2^{n-1}$，那这是怎么来的呢？

我们考虑递推，令 $f_i$ 表示将 $i$ 个同一柱子上的圆盘移动至另一个柱子上的最小步数，则有
$$
f_i=2f_{i-1}+1
$$
且 $f_1=1$。易知通项公式为 $f_i=2^i-1$。

顺着这种递推的思路，又根据题面中区间就是按照圆盘大小来划分，我们定义 $F_{l,r,t}$ 表示将 $[l,r]$ 内的圆盘移动至柱子 $t$ 所需的最小步数，其中 $t \in \lbrace 1,2,3\rbrace$。同理有递推式：
$$
F_{l,r,t} = \begin{cases}
  F_{l,r-1,t} & p_r=t \\
  F_{l,r-1,6-p_r-t}+1+f_{r-l+1} & p_r \ne t
\end{cases}
$$
从 $r$ 到 $l$ 考虑，第一种就是当前盘已在目标柱，需要算出前面的步数；第二种就是需要把前面的盘移动至空柱 $6-p_r-t$，把 $r$ 移动到 $t$，再把前面的盘移动至 $t$ 上。

整理，也即
$$
F_{l,r,t} = \begin{cases}
  F_{l,r-1,t} & p_r=t \\
  F_{l,r-1,6-p_r-t}+2^{r-l} & p_r \ne t
\end{cases}
$$

接下来，考虑固定 $l$，将 $F_{l,r,t}$ 展开。注意到转移的过程是如下的形式：最开始 $p_i=t$ 的连续段无贡献，目标柱不变；当出现 $p_i \ne t$ 时，贡献为 $2^{r-l}$，目标柱改为空柱。

因此可以得到以下展开式：
$$
F_{l,r,t}=\sum_{i=l}^r [p_i \ne t_i] \cdot 2^{i-l}=2^{-l} \sum_{i=l}^r [p_i \ne t_i] \cdot 2^i
$$
其中 $t_i$ 表示从 $r$ 开始递推到 $i$ 时的**当前目标柱**。

然后我们发现后面那个区间求和式可以用线段树维护，转移过程就相当于线段树合并的时候**从右往左**合并。单点修改的时候即为重建叶子，然后往上的链全都重新合并。时间复杂度 $\Omicron((n+q)\log n)$。

::::success[目前是全谷最优解]
```cpp
#include <bits/stdc++.h>

using namespace std;
using i64 = long long;
const int N = 1e5 + 10, P = 998244353;
#define lc u << 1
#define rc u << 1 | 1

int n, q, p[N], pw[N], inv[N], I;

int fpow(int a, int b) {
  int ret = 1;
  for (; b; b >>= 1, a = 1LL * a * a % P)
    if (b & 1) ret = 1LL * ret * a % P;
  return ret;
}

struct Info {
  int s[4], nt[4];
} tr[N << 2];
Info operator + (const Info &A, const Info &B) {
  Info ans;
  for (int t = 1; t <= 3; t++)
    ans.s[t] = (B.s[t] + A.s[B.nt[t]]) % P, ans.nt[t] = A.nt[B.nt[t]];
  return ans;
}

void buildleaf(int u, int i, int o = 0) {
  if (o) p[i] = o;
  for (int t = 1; t <= 3; t++) {
    if (p[i] == t) tr[u].s[t] = 0, tr[u].nt[t] = t;
    else tr[u].s[t] = pw[i], tr[u].nt[t] = 6 - p[i] - t;
  }
}
void build(int u, int l, int r) {
  if (l == r) return buildleaf(u, l);
  int mid = l + r >> 1;
  build(lc, l, mid), build(rc, mid + 1, r);
  tr[u] = tr[lc] + tr[rc];
}
void upd(int u, int l, int r, int i, int v) {
  if (l == r) return buildleaf(u, l, v);
  int mid = l + r >> 1;
  if (i <= mid) upd(lc, l, mid, i, v);
  else upd(rc, mid + 1, r, i, v);
  tr[u] = tr[lc] + tr[rc];
}
Info qry(int u, int l, int r, int s, int t) {
  if (s <= l && r <= t) return tr[u];
  int mid = l + r >> 1;
  if (t <= mid) return qry(lc, l, mid, s, t);
  if (s > mid) return qry(rc, mid + 1, r, s, t);
  return qry(lc, l, mid, s, t) + qry(rc, mid + 1, r, s, t);
}

int main() {
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin >> n >> q, pw[0] = inv[0] = 1, I = fpow(2, P - 2);
  for (int i = 1; i <= n; i++)
    cin >> p[i], pw[i] = 2LL * pw[i - 1] % P, inv[i] = 1LL * inv[i - 1] * I % P;
  build(1, 1, n);
  while (q--) {
    string s;
    int x, y;
    cin >> s >> x >> y;
    if (s[0] == 'c') upd(1, 1, n, x, y);
    else cout << 1LL * qry(1, 1, n, x, y).s[1] * inv[x] % P << "\n";
  }
  return 0;
}
```
::::
