重量范围很小的 0/1 背包，考虑枚举重量 $i$，可以发现选择的重量 $=i$ 的物品是按价值从大到小排序后的一段前缀，记选择 $j$ 个的权值为 $v_{i,j}$。然后设 $f_{i,j}$ 表示重量 $\le i$ 且背包大小为 $j$ 时的最大权值，按 $\bmod i$ 分类后转移是 $f_j = \max\limits_{k\le j}g_k+v_{i,j-k}$ 的形式。而 $w(l,r)=v_{r-l}$ 由于 $v$ 是凸的自然满足四边形不等式，所以直接套个决策单调性优化即可，时间复杂度 $\mathcal O(n\log n+ sk\log k)$。

:::info[建议在题解中放上代码]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for (int i = l; i <= r; i ++)
#define rrp(i,l,r) for (int i = l; i >= r; i --)
using namespace std;
typedef long long LL;
const int N = 1e5 + 5, M = 305;

int n, k;
priority_queue<int> w[M];
LL f[N], val[N], g[N], p[N], h[N];

void get(int i, int j) {
  LL w = val[j - i] + h[i];
  if (w > g[j]) g[j] = w, p[j] = i;
}

void solve(int l, int r) {
  if (l + 1 >= r) return get(r, r);
  int mid = l + r >> 1;
  rep (i, p[l], p[r]) get(i, mid); solve(l, mid);
  rep (i, l, mid) get(i, r); solve(mid, r);
}

void fakemain() {
  cin >> n >> k;
  rep (i, 1, n) {
    int s, v; cin >> s >> v;
    w[s].push(-v);
    if (w[s].size() > (k / s)) w[s].pop();
  }
  rep (i, 1, 300) if (w[i].size()) {
    int len = min<int>(k / i, w[i].size());
    rep (j, 1, len) val[j] = -w[i].top(), w[i].pop();
    reverse(val + 1, val + 1 + len);
    rep (j, 1, len) val[j] += val[j - 1];
    rep (j, len + 1, k / i) val[j] = val[j - 1];
    rep (c, 0, min(k, i - 1)) {
      int m = (k - c) / i;
      rep (u, 0, m) h[u] = f[c + i * u], p[u] = 0, g[u] = h[0] + val[u];
      solve(0, m);
      rep (u, 0, m) f[c + i * u] = g[u];
    }
  }
  rep (i, 1, k) cout << f[i] << " \n"[i == k];
}

signed main() {
  cin.tie(0)->ios::sync_with_stdio(0);
  int T = 1;
  // cin >> T;
  while (T --) fakemain();
  cerr << 1. * clock() / CLOCKS_PER_SEC << "s\n";
}
```
:::
