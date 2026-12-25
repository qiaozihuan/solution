## 题意
有一条数轴。数轴上有 $n$ 个点。对于第 $i$ 个点，其位置为 $l_i$，如果在时间 $t_i$ 经过它，可以获得 $m_i$ 的收获。

有一个人在数轴上行走。他可以数轴上的任意方向走。沿数轴正方向（向右）每行走 $1$ 的距离，就要花费 $d$ 的代价，反之，若向左走，每单位距离就要花费 $u$ 的代价。他的移动可以看作瞬移，且可以在某一点停留任意时间。

定义最终收益为收获减去代价，求收益最大值。

## 思路

这题作为模拟赛 T3 还是太神了。教练造的神秘数据把本题 60pts 做法变成了 95pts。

回来看题。我们先从 $t_i$ **互不相同**的特殊性质入手。

首先这看起来就像 DP 不是么。考虑线性 DP。题目要求按时间从小到大访问，那就先按照时间从小到大排序。然后比较显然的是有一个 $O(n ^ 2)$ DP 如下：
- 定义 $dp_i$ 表示考虑前 $i$ 个点中，当前最后选择的点是 $i$（也即当前在 $i$ 点处）时的最大收益。转移如下：
  $$
  dp_i \leftarrow dp_j + |l_i - l_j| \times \begin {cases} d, & l_i > l_j \\ u, & l_i < l_j \end {cases}, \qquad 1 \le j < i
  $$

这样直接转移显然是 $O(n ^ 2)$ 的。一个常见的技巧是用两棵线段树来分别维护 $l_j > l_i$ 和 $l_j < l_i$ 的两种情况，把绝对值拆分再写入线段树即可，这里不讲了。因为 $l_i$ 互不相同，所以可以直接用权值线段树。

上面是 60pts 做法，也是我考场上想到的做法。在上面的做法中，$t_i$ 互异的性质并没有明显的体现出来，这里再说一下：当 $t_i$ 相等时，这个做法可能不会依从最优的顺序选取这些点。所以是错误的。

现在来看正解。可以发现，对于 $t$ 相等的点，只有可能是按 $l$ 从小到大或是从大到小来选取一个连续段。因为其他方式一定不优。~~我场上想到了但是觉得是错解没写啊。~~

所以，对于每个 $t$ 存储所有 $l, m$ 的信息，然后从小到大枚举 $t$。对于同一个 $t$，按照上述方式做两遍 DP，优化方式与 60 分做法相同。注意正着做完一遍之后一定要清空当前 $t$ 内修改过的点，对于每个位置都记录最优答案，在 DP 完成后再写入线段树。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define localtest
#define int ll

using namespace std;
using ll = long long;
using pii = pair<int, int>;

const int MAXN = 5e5 + 10, INF = 2e9;

struct SegTree {
  int dat[MAXN << 2];
  #define mid (l + r >> 1)
  #define lc root << 1
  #define rc root << 1 | 1
  #define LC lc, l, mid
  #define RC rc, mid + 1, r
  void build(int root, int l, int r) {
    if (l == r) {
      dat[root] = -INF;
      return;
    }
    build(LC), build(RC);
    dat[root] = max(dat[lc], dat[rc]);
  }
  void update(int root, int l, int r, int pos, ll val) {
    if (l == r) {
      dat[root] = val;
      return;
    }
    pos <= mid ? update(LC, pos, val) : update(RC, pos, val);
    dat[root] = max(dat[lc], dat[rc]);
  }
  int query(int root, int l, int r, int L, int R) {
    if (L <= l && R >= r) return dat[root];
    if (L > R || L > r || R < l) return -INF;
    return max(query(LC, L, R), query(RC, L, R));
  }
} T[2];

int n, u, d, s, dp[MAXN];
vector<pii> arr[MAXN];

signed main() {
  #ifndef localtest
  freopen("salesman.in", "r", stdin);
  freopen("salesman.out", "w", stdout);
  #endif
  cin.tie(0)->sync_with_stdio(0);
  cin >> n >> u >> d >> s;
  int maxt = 0, L = s;
  for (int i = 1, t, l, m; i <= n; i++) {
    cin >> t >> l >> m;
    maxt = max(maxt, t), L = max(L, l);
    arr[t].push_back({l, m});
  }
  arr[++maxt].push_back({s, 0});
  T[0].build(1, 1, L), T[1].build(1, 1, L);
  T[0].update(1, 1, L, s, -s * u);
  T[1].update(1, 1, L, s, s * d);
  fill(dp + 1, dp + L + 1, -INF);
  for (int i = 1; i <= maxt; i++) {
    sort(arr[i].begin(), arr[i].end());
    for (auto &[l, m] : arr[i]) {
      int val1 = T[0].query(1, 1, L, l + 1, L) + l * u;
      int val2 = T[1].query(1, 1, L, 1, l - 1) - l * d;
      int now = max(val1, val2) + m;
      dp[l] = max(dp[l], now);
      T[0].update(1, 1, L, l, now - l * u);
      T[1].update(1, 1, L, l, now + l * d);
    }
    for (auto &[l, m] : arr[i]) {
      T[0].update(1, 1, L, l, -INF);
      T[1].update(1, 1, L, l, -INF);
    }
    sort(arr[i].begin(), arr[i].end(), greater<pii>());
    for (auto &[l, m] : arr[i]) {
      int val1 = T[0].query(1, 1, L, l + 1, L) + l * u;
      int val2 = T[1].query(1, 1, L, 1, l - 1) - l * d;
      int now = max(val1, val2) + m;
      dp[l] = max(dp[l], now);
      T[0].update(1, 1, L, l, now - l * u);
      T[1].update(1, 1, L, l, now + l * d);
    }
    for (auto &[l, m] : arr[i]) {
      T[0].update(1, 1, L, l, dp[l] - l * u);
      T[1].update(1, 1, L, l, dp[l] + l * d);
    }
  }
  cout << max(0ll, dp[s]);
  return 0;
}
```
:::
