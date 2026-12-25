这是官方题解由 DeepSeek-Reasoner 转为简体中文后的文章。

### Subtask 1

此为经典的区间并集问题，可以按左界排序后尝试扩张目前的区间或是变成新的区间，最后将并集的所有区间长度加总即为答案。

总复杂度 $O(n\log n)$。

### Subtask 2

令 $dp_{i,j}$ 为将前 $i$ 个区间切成 $j$ 段的最大分数，$f(i,j)$ 为第 $i$ 到第 $j$ 个区间的并集总长度。我们有
$$dp_{i,j}=\min_{1\le x\le i}\left(dp_{x-1,j-1}+f(x,i)\right)$$

我们可以 $O(n^3)$ 算出所有的 $f(i,j)$：考虑维护 $f(i,j)$ 的并集区间集合 $S_{i,j}$，当我们想加入第 $(j+1)$ 个区间算出 $f(i,j+1)$ 时，只需花 $O(\|S_{i,j}\|)$ 的时间算出该区间如何影响 $S_{i,j}$ 并得到 $S_{i,j+1}$。

所以总复杂度为 $O(n^2k+n^3)$。

### Subtask 3

考虑同样的 dp 定义和转移。假设我们已经有所有的 $dp_{*,j}$，而现在我们想要得到所有的 $dp_{*,j+1}$。

对于 $i=1,2,\ldots,n$，我们需要能快速询问 $\min_{1\le x\le i}\left(dp_{x-1,j}+f(x,i)\right)$。

考虑使用线段树维护 $A_x=dp_{x-1,j}+f(x,i)$ 的区间最小值。(其实只要前缀最小值。)
当 $i\to i+1$ 时，我们需要更新 $f(x,i)$ 对 $A_x$ 的贡献成 $f(x,i+1)$。对于所有 $l_{i+1}\le c\le r_{i+1}$ 的颜色 $c$，假设上一次出现的位置是 $last_c$，则可以发现会被影响($+1$)的 $x$ 范围是 $[last_c+1,i+1]$。也就是说，只要对 $[last_c+1,i+1]$ 进行区间加值即可。

在这个 subtask 我们有 $l_{i+1}=r_{i+1}$，所以每次往下考虑 $i\to i+1$ 时，只需要考虑一个颜色的影响，而所有线段树上的操作都是 $O(\log n)$，因此总复杂度为 $O(nk\log n)$。

### Subtask 4

我们沿用 Subtask 3 的想法，但是现在往下考虑 $i\to i+1$ 时，被影响的颜色可能很多，要考虑如何加速。

首先，与其用一个 $last$ 数组记录每个颜色上次出现的时刻，我们维护一群 $(L,R,last)$ 的集合 $S$，其中每个 $(L,R,last)$ 代表颜色 $[L,R]$ 上次出现的时间是 $last$。$S$ 可以用 `std::set` 等数据结构维护。

往下考虑 $i\to i+1$ 时，考虑 $[l_{i+1},r_{i+1}]$ 对 $S$ 的影响。可以想像对于 $S$ 中的 $(L,R,last)$，如果 $[L,R]$ 和 $[l_{i+1},r_{i+1}]$ 有交集 $[L',R']$，则代表我们要对线段树上的 $[last+1,i+1]$ 区间加上 $(R'-L'+1)$，而 $S$ 则要把 $(L,R,last)$ 的 $[L',R']$ 部分拿掉，或是如果 $[L',R']=[L,R]$ 则整个拿掉。把 $S$ 该更新和删除的区间处理后，再将 $(l_{i+1},r_{i+1},i+1)$ 插入 $S$ 就完成这次更新了。

这样或许会一次更新很多个区间，但事实上，均摊起来仍然只有 $O(n)$ 次区间加值！考虑 $\|S\|$ 的变化，假设在考虑 $[l_{i+1},r_{i+1}]$ 之前 $\|S\|=s$，之后 $\|S\|=s'$，过程中做了 $t$ 次区间加值。观察到这个区间最多和两个 $S$ 中的区间部分相交，剩下有相交的必定是被完全覆盖，因此 $\|S\|$ 会因此减少至少 $t-2$，而加入 $(l_{i+1},r_{i+1},i+1)$ 会让 $\|S\|$ 增加 $1$，所以 $s-s'\ge t-2-1=t-3$。因此 $\sum t\le 3n+\|S_\mathrm{start}\|-\|S_\mathrm{final}\|\le 3n$。

由于每层 dp 均摊起来依然只有 $O(n)$ 次区间加值，总复杂度仍然是 $O(nk\log n)$。

### Remark

Subtask 4 有机会被卡常，毕竟 $O(nk)$ 个 set 操作加上 $O(nk)$ 次线段树操作是挺大的。

这部分官解做了一个简单的优化。注意到以上区间加值的事件集合对于现在在考虑切第几段是独立的，所以只要 $O(n)$ 个 set 操作就可以知道每一轮在算 $dp_{*,j}$ 时，线段树该有哪些事件。而实测用以上方法把 set 操作次数从 $O(nk)$ 变成 $O(n)$ 会快一倍以上。

官解的执行时间为 $2$ 秒整，所以时限 $6$ 秒应该不至于卡很紧，如果被卡到的话可能真的是实现常数过大了。(验题者就算没有上述的优化还是能通过。)

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<ll, ll> pll;

#define rep(i, n) for (int i = 0; i < n; i++)
#define rep1(i, n) for (int i = 1; i <= n; i++)
#define F first
#define S second
#define pb push_back

const int N = 1e5 + 5;
const int K = 21;
const int C = 1e9;
const ll INF = 1e18;

ll l[N], r[N], dp[K][N];

ll st[N << 2], tag[N << 2];
void build(int l, int r, int id) {
  tag[id] = st[id] = 0;
  if (l == r)
    return;
  else {
    int mid = (l + r) >> 1;
    build(l, mid, id << 1);
    build(mid + 1, r, id << 1 | 1);
  }
}
void givetag(ll x, int id) {
  tag[id] += x;
  st[id] += x;
}
void tagdown(int id) {
  if (tag[id] == 0)
    return;
  givetag(tag[id], id << 1);
  givetag(tag[id], id << 1 | 1);
  tag[id] = 0;
}
void upd(int l, int r, int ql, int qr, ll x, int id) {
  if (ql <= l && r <= qr)
    givetag(x, id);
  else {
    tagdown(id);
    int mid = (l + r) >> 1;
    if (ql <= mid)
      upd(l, mid, ql, qr, x, id << 1);
    if (qr > mid)
      upd(mid + 1, r, ql, qr, x, id << 1 | 1);
    st[id] = max(st[id << 1], st[id << 1 | 1]);
  }
}
ll qry(int l, int r, int ql, int qr, int id) {
  if (ql <= l && r <= qr)
    return st[id];
  else {
    tagdown(id);
    int mid = (l + r) / 2;
    ll res = -INF;
    if (ql <= mid)
      res = max(res, qry(l, mid, ql, qr, id << 1));
    if (qr > mid)
      res = max(res, qry(mid + 1, r, ql, qr, id << 1 | 1));
    return res;
  }
}

signed main() {
  ios::sync_with_stdio(false);
  cin.tie(0);

  int n, k;
  cin >> n >> k;
  rep1(i, n) cin >> l[i] >> r[i];

  vector<vector<pll>> events(n + 1);
  set<pll> s;
  s.insert({0, 0});
  rep1(i, n) {
    auto it = s.upper_bound({l[i], -1});
    it--;
    ll L, R, cur;
    while (it != s.end() && (*it).F <= r[i]) {
      L = (*it).F;
      R = (next(it) == s.end() ? C : (*next(it)).F - 1);
      cur = (*it).S;
      events[i].pb({cur + 1, min(R, r[i]) - max(L, l[i]) + 1});
      if (L >= l[i])
        it = s.erase(it);
      else
        it++;
    }

    s.insert({l[i], i});
    if (R > r[i])
      s.insert({r[i] + 1, cur});
  }

  rep1(i, k) {
    build(1, n, 1);
    rep1(j, n) {
      upd(1, n, j, j, dp[i - 1][j - 1], 1);
      for (auto [L, x] : events[j])
        upd(1, n, L, j, x, 1);
      dp[i][j] = qry(1, n, 1, j, 1);
    }
    cout << dp[i][n] << " \n"[i == k];
  }
}
```
