### [P11661 无聊](https://www.luogu.com.cn/problem/P11661)

对 $a$ 建出大根笛卡尔树。设当前区间为 $[l, r]$，最大值位置为 $p$，左右区间长度分别为 $X$ 和 $Y$。不妨设 $X < Y$，那么根据经典结论，$\sum X = \mathcal{O}(n\log n)$。设当前模数为 $m$，我们对每个左区间的 $a_i(l\leq i \leq p)$，求出有多少个右区间的 $a_j(p\leq j\leq r)$ 使得 $a_i\equiv a_j\pmod m$。

当 $m$ 较小的时候，把所有询问离线下来，把右区间拆成两个前缀相减，扫描线时对每个 $k$ 维护当前前缀有多少个数模 $m$ 余 $k$，即可 $\mathcal{O}(1)$ 回答左区间的每个位置的询问，总复杂度 $\mathcal{O}(mn + n\log n)$。

当 $m$ 较大的时候，在值域内使得 $a_i\equiv v\pmod m$ 的 $v$ 较少。如果我们已经有 $a_{p\sim r}$ 的桶（可类似树上启发式合并维护，也可以离线），那么可以暴力 $\mathcal{O}(\frac V m)$ 查询。取 $m = \mathcal{O}(\sqrt {V})$，那么当前区间的复杂度是 $\mathcal{O}(X\sqrt V)$，无法接受。

但是我们显然有 $\mathcal{O}(X + Y)$ 的做法。这样就有复杂度的递归式
$$
T(m) = T(X) + T(Y) + \min(m, X \sqrt V)
$$
其中 $X + Y = m$ 且忽略了 $\min$ 前面的常数。

可以证明 $T(n)\leq 2n\sqrt V\frac {\log n} {\log \sqrt V}$。考虑不断分裂区间直到长度不超过 $\frac n {\sqrt V}$。定义好分裂是 $X > \frac m {\sqrt V}$，坏分裂是 $X \leq \frac m {\sqrt V}$。好分裂的代价是 $m$，且最多只会好分裂 $\sqrt V$ 次（此时区间长度不超过 $\frac n {\sqrt V}$），即层数不超过 $\sqrt V$，于是代价不超过 $n\sqrt V$。而坏分裂出来的 $X$ 不会继续分裂（$m\leq n$），所以坏分裂的总代价不超过 $(\sum X)\sqrt V\leq n\sqrt V$。设分裂出的区间长度分别是 $L_{1\sim k}$ 其中 $L_i\leq \frac n {\sqrt V}$，则
$$
\begin{aligned}
T(n) & \leq \sum_{i = 1} ^ k T(L_i) + 2n\sqrt V \\
& \leq 2L_i\sqrt V \frac {\log \frac n {\sqrt V}} {\log \sqrt V} + 2n\sqrt V \\
& \leq 2n\sqrt V \left(\frac {\log n - \log \sqrt V}{\log \sqrt V} + 1\right) \\
& = 2n\sqrt V \frac {\log n} {\log \sqrt V}
\end{aligned}
$$

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
mt19937 rnd(1064);
int rd(int l, int r) {
  return rnd() % (r - l + 1) + l;
}
bool Mbe;

constexpr int N = 5e5 + 5;
int n, a[N], b[N], ls[N], rs[N];
int top, stc[N], buc[N], buc2[N];
ll ans;

void add(int l, int r, int v) {
  for(int i = l; i <= r; i++) buc[b[i]] += v;
}
void dfs(int l, int r, int x) {
  if(l == r) return buc[b[x]]++, ans++, void();
  if(l > r) return;
  int X = x - l, Y = r - x, flag = 0;
  if(X < Y) {
    dfs(l, x - 1, ls[x]);
    add(l, x - 1, -1);
    dfs(x + 1, r, rs[x]);
    if(X * 5e5 / a[x] < X + Y) {
      int c = b[x] % a[x];
      for(int p = l; p <= x; p++) {
        int R = b[p] % a[x];
        ans += c == R;
        for(int q = R; q < N; q += a[x]) ans += buc[q];
      }
      flag = 1;
    }
    add(l, x, 1);
  }
  else {
    dfs(x + 1, r, rs[x]);
    add(x + 1, r, -1);
    dfs(l, x - 1, ls[x]);
    if(Y * 5e5 / a[x] < X + Y) {
      int c = b[x] % a[x];
      for(int p = x; p <= r; p++) {
        int R = b[p] % a[x];
        ans += c == R;
        for(int q = R; q < N; q += a[x]) ans += buc[q];
      }
      flag = 1;
    }
    add(x, r, 1);
  }
  if(!flag) {
    memset(buc2, 0, a[x] + 2 << 2);
    int c = b[x] % a[x];
    for(int p = x, R; p <= r; p++) buc2[R = b[p] % a[x]]++, ans += c == R;
    for(int p = l; p < x; p++) ans += buc2[b[p] % a[x]];
  }
}

bool Med;
int main() {
  fprintf(stderr, "%.3lf\n", (&Mbe - &Med) / 1048576.0);
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n;
  for(int i = 1; i <= n; i++) cin >> a[i];
  for(int i = 1; i <= n; i++) cin >> b[i];
  for(int i = 1; i <= n; i++) {
    while(top && a[stc[top]] <= a[i]) ls[i] = stc[top--];
    rs[stc[top]] = i, stc[++top] = i;
  }
  dfs(1, n, stc[1]), cout << ans << "\n";
  fprintf(stderr, "%.3lf\n", 1.0 * clock() / CLOCKS_PER_SEC);
  return 0;
}
```
