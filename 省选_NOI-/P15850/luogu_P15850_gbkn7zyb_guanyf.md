无脑 $\log^2$ 做法。

猫树分治，然后左右两边各自先用栈消掉，发现左右合并后一定是形如这样 $\texttt{***abc|cba**}$，维护栈的时候顺便维护哈希，二分即可。

问题是我们 $r$ 扫的时候是可以维护出栈的，但是就要维护每一个 $l$ 的栈。可持久化空间可能过不去，发现每次栈大小只会加一或者减一，也就是总的变动的点的个数是 $\operatorname{O}(len)$ 的。启发我们这么做：当栈大小 $top$ 增加时，将栈顶这个元素加入 $v_{top}$ 这个 `vector`。也就是当我们要查 $l$ 这个时刻栈的第 $k$ 项时候，只需要找到 $v_{k}$ 在 $l$ 之前最后一次修改即可，可以二分找到。

也就是说，总的时间复杂度是猫树分治的一个 $\log$，还有查询的两个 $\log$，常数很小，轻松通过。

```cpp
#include <bits/stdc++.h>
#define rep(i, x, y) for (int i = x; i <= y; i++)
#define per(i, x, y) for (int i = x; i >= y; i--)
#define chkmax(x, y) (x = max(x, y))
#define chkmin(x, y) (x = min(x, y))
#define pb push_back
// #define int long long
using namespace std;

const int MAXN = 1e6 + 5;

int n, q, c[MAXN], ans[MAXN];
struct node {
  int l, r, id;
};
vector<node> o0;
using ll = long long;
const ll base = 367, mod = 100000921;
int top, sk[MAXN], len[MAXN];
ll hs[MAXN];
vector<pair<int, ll>> vec[MAXN];
vector<pair<int, int>> qe[MAXN];

void solve(int l, int r, vector<node> o) {
  if (!o.size()) return;
  if (l == r) { 
    for (auto [L, R, id] : o) ans[id] = 1;
    return;
  }
  int mid = l + r >> 1;
  vector<node> L, R;
  rep(i, mid + 1, r) qe[i].clear();
  for (auto i : o) {
    if (i.r <= mid) L.pb(i);
    else if (i.l > mid) R.pb(i);
    else qe[i.r].pb({i.l, i.id});
  }
  rep(i, 0, mid - l + 1) vec[i].clear();
  top = 0;
  per(i, mid, l) {
    if (top && sk[top] == c[i]) top--;
    else {
      sk[++top] = c[i], hs[top] = (hs[top - 1] * base + c[i]) % mod;
      vec[top].pb({-i, hs[top]});
    }
    len[i] = top;
  }
  top = 0;
  rep(i, mid + 1, r) {
    if (top && sk[top] == c[i]) top--;
    else sk[++top] = c[i], hs[top] = (hs[top - 1] * base + c[i]) % mod;

    for (auto [j, id] : qe[i]) {
      int tl = 0, tr = min(top, len[j]);
      for (; tl < tr;) {
        int tmid = (tl + tr >> 1) + 1;
        ll val = (*prev(lower_bound(vec[tmid].begin(), vec[tmid].end(), (pair<int, ll>){-j + 1, 0}))).second;
        if (hs[tmid] == val) {
          tl = tmid;
        } else {
          tr = tmid - 1;
        }
      }
      ans[id] = top + len[j] - 2 * tl;
    }
  }
  if (l != r) solve(l, mid, L), solve(mid + 1, r, R);
}

signed main() {
#ifndef ONLINE_JUDGE
  // freopen(".in", "r", stdin);
#endif
  cin.tie(0)->ios::sync_with_stdio(0);
  cin >> n >> q;
  rep(i, 1, n) cin >> c[i];
  rep(i, 1, q) {
    int l, r;
    cin >> l >> r, o0.pb({l, r, i});
  }
  solve(1, n, o0);
  rep(i, 1, q) cout << ans[i] << '\n';
  return 0;
}
```
