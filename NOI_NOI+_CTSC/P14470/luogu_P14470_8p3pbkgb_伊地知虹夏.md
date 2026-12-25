这是个有向图博弈，考虑其 SG 函数，设 $f_{l,r}$ 表示区间 $[l,r]$ 的 SG 函数值，枚举删除哪个进行转移即可做到 $\mathcal O(n^2 V)$。

考虑减少要预处理的区间数量以平衡复杂度。

转移 $[l,r]$ 时，删除 $x$ 后转移到的区间 $[l',r']$ 一定满足：

- $a_{l'-1} = a_{r'+1} = x$ 且区间中不存在 $x$；或
- $l' = l$ 且区间中不存在 $a_{r'+1} = x$

其中满足第一条性质的区间有 $\mathcal O(n)$ 个，满足第二条性质的区间有 $\mathcal O(nV)$ 个。

那么只要算出这些区间的答案即可 $\mathcal O(V)$ 查询，这里有个细节是要按照 $r$ 从大到小排序维护前缀异或和才能做到 $\mathcal O(nV^2)$ 预处理。

::::info[代码（次劣解）]
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define rep(i,l,r) for (auto i = l; i <= r; i ++)
#define rrp(i,l,r) for (auto i = l; i >= r; i --)
using namespace std;
typedef long long LL;
const int N = 1e5 + 5;

int n, q, a[N], pre[N][35], suf[N][35], sum[N], cnt;
__gnu_pbds::gp_hash_table<int, int8_t> gp[N];
set<pair<int, int>> vec;

int calc(int l, int r) {
  if (l >= r) return (l == r);
  if (gp[l].find(r) != gp[l].end()) return gp[l][r];
  ++ cnt;
  vector<int> hg; static bool vis[35];
  bool db = (l == 2 && r == 8);
  rep (x, 1, 32) {
    if (pre[r][x] < l) continue;
    int i = suf[l][x], j = pre[r][x];
    hg.emplace_back(calc(l, i - 1) ^ calc(j + 1, r) ^ sum[j] ^ sum[i]);
  }
  rep (i, 0, 32) vis[i] = 0;
  for (auto i : hg) vis[i] = 1;
  int j = 0; while (vis[j]) ++ j;
  return gp[l][r] = j;
}

vector<pair<int, int>> hg; 
void fakemain() {
  cin >> n >> q;
  rep (i, 1, n) cin >> a[i];
  rep (i, 1, n) {
    rep (j, 1, 32) pre[i][j] = pre[i - 1][j];
    rep (j, 1, 32) if (pre[i][j] > 0) 
      hg.emplace_back(pre[i][j] + 1, i - (j == a[i]));
    pre[i][a[i]] = i;
  }
  rep (i, 1, 32) suf[n + 1][i] = n + 1;
  rrp (i, n, 1) {
    rep (j, 1, 32) suf[i][j] = suf[i + 1][j];
    rep (j, 1, 32) if (suf[i][j] <= n) 
      hg.emplace_back(i + (j == a[i]), suf[i][j] - 1);
    suf[i][a[i]] = i;
  }
  // for (auto [l, r] : vec) hg.emplace_back(l, r);
  sort(hg.begin(), hg.end(), [&](auto x, auto y) {
    return x.second != y.second ? x.second < y.second : x.first > y.first;
  });
  for (auto [l, r] : hg) if (l <= r + 1) {
    int val = calc(l, r);
    if (a[l - 1] == a[r + 1]) sum[r + 1] = sum[l - 1] ^ val;
  }
  assert(cnt <= n * 64);
  rep (i, 1, q) {
    int l, r; cin >> l >> r;
    cout << (calc(l, r) ? "Toni" : "Jakov") << '\n';
  }
}

void file(string s) {
  freopen((s + ".in").c_str(), "r", stdin);
  freopen((s + ".out").c_str(), "w", stdout);
}

signed main() {
  // file("sa");
  cin.tie(0)->ios::sync_with_stdio(0), cout.tie(0);
  int T = 1;
  // cin >> T;
  while (T --) fakemain();
  cerr << 1. * clock() / CLOCKS_PER_SEC << "s\n";
  return 0;
}
```
::::
