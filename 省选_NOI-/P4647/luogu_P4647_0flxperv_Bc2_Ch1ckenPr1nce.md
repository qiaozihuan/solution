## Solution

需要换到高度 $h_i$ 的角度看看题。

考虑令高度为 $h$ 的帆布有 $S$ 个，则高度 $h$ 的**代价**为 $1 + 2 + \cdots + (S - 2) + (S - 1) = \cfrac{S(S - 1)}{2}$。

代价可以近似的看成**函数** $y = \frac{1}{2}S^2$。那么显然，对于单个高度 $S$ 越大增长速度越快，所以需要尽量的把 $S$ 的分布平均一下。

怎么做呢？可以让帆布尽量错开。

由于所有的旗杆都必须放置在 $[1, h_i]$ 之间，那么想一下就可以得出一个结论：高处（即 $h$ 较大）的位置**更加稀少**。

考虑按旗杆大小从小到大排序，以便于解决问题。

假设现在处理到了第 $i$ 个旗杆，那么我们应该选择高度在 $[1, h_i]$ 中且此高度帆布数量较少的高度放置帆布。显然，选取帆布数量最少的 $k_i$ 的高度即可。

接下来怎么办？根据日常技巧的累计，遇到这种情况最适宜的就是**维护一个桶**。

设所有旗杆的 $h_i$ 的最大值是 $M$，那么维护桶 $c_1, c_2, \cdots, c_M$ 表示所有高度的帆布数量按**从多到少**排序后的序列。

对于第 $i$ 个旗杆，我们需要找到最后 $k_i$ 个，即在位置 $p = h_i - k_i + 1$ 到位置 $h_i$ 的 $c_i$ 来放置帆布。

如果直接让最后 $k_i$ 个 $c_i$ 整体**加上** $1$，那么就会破坏 $c$ 序列的单调性。

作者模拟赛的时候就没想到下一步了。

到底怎么办呢？

对于值小于 $c_p$ 的元素，显然，由于我们的操作是整体 $+1$，所以这一部分操作完后最大的也才正好达到 $c_p$，不影响整体单调性。

但是，如果我们把值等于 $c_p$（$p$ 的含义见上文）的 $c_i$ 全部加上 $1$，就可能会超过一些 $c_i$ 到前面去了。

比如说，$c$ 的一部分为 $[6, 5, 5, 4, 4, 4]$，我们现在把最后 $2$ 个 $c_i$ 加上 $1$，就会变为 $[6, 5, 5, 5, 5, 4]$。这一部分就需要特殊处理了。

考虑令 $c_{l - 1} \neq c_l = c_{l + 1} = \cdots = c_r \neq c_{r + 1}$（即值为 $c_p$ 的区间为 $[l, r]$），则我们需要对区间 $[l, l + k_i - h_i + r - 1]$ 和 $[r + 1, h_i]$ 进行区间加操作即可。

可以通过二分查找或者其他方法找到 $l, r$。

这部分建议手玩一下验证，这里作者先展示一个例子。

假设 $c = [9, 8, 8, 6, 5, 5, 5, 3, 1, 1]$，且 $h_i = 9$，$k_i = 3$，则 $p = 7$，$c_p = 5$，$l = 5$，$r = 7$。

将区间 $[7, 10]$ 加上 $1$，变为 $c' = [9, 8, 8, 6, 6, 5, 5, 4, 2, 2]$。

观察到 $[3, 1, 1]$ 直接对应 $[4, 2, 2]$，验证得 $[r + 1, h_i]$ 单调性不变。$[6, 5, 5, 5]$ 变为 $[6, 6, 5, 5]$，有变化的区间为 $[l, l + k_i - h_i + r - 1]$，即 $[5, 5]$。

做完了，代码难点就在写**线段树**。

时间复杂度 $\mathcal{O}(n \log^2 m)$，能过。用线段树处理 $l, r$ 可以使时间更加优秀，但个人感觉这样写容易理解。

## Code

实现有一点细节，建议看看。

```cpp
#include <bits/stdc++.h>

using namespace std;

using ll = long long;
using ull = unsigned long long;

const int kMaxN = 1e5 + 20;

ll n, mxh, ans;

struct Sail {
  ll h, k;
  bool operator< (const Sail &b) const {
    return h < b.h;
  }
} a[kMaxN];

struct Node {
  ll l, r, mn, mx, tg;
} tr[kMaxN << 2];

ll ls(ll u) {
  return (u << 1);
}

ll rs(ll u) {
  return (u << 1 | 1);
}

void PushUp(ll u) {
  tr[u].mn = min(tr[ls(u)].mn, tr[rs(u)].mn);
  tr[u].mx = max(tr[ls(u)].mx, tr[rs(u)].mx);
}

void Build(ll u, ll l, ll r) {
  tr[u].l = l, tr[u].r = r, tr[u].tg = 0;
  if (l == r) {
    return;
  }
  ll mid = (l + r) >> 1;
  Build(ls(u), l, mid);
  Build(rs(u), mid + 1, r);
  PushUp(u);
}

void Add(ll u, ll val) {
  tr[u].mn += val, tr[u].mx += val, tr[u].tg += val;
}

void Pushdown(ll u) {
  if (tr[u].tg) {
    Add(ls(u), tr[u].tg);
    Add(rs(u), tr[u].tg);
    tr[u].tg = 0;
  }
}

void Modify(ll u, ll l, ll r, ll val) {
  if (l <= tr[u].l && tr[u].r <= r) {
    Add(u, val);
    return;
  }
  Pushdown(u);
  ll mid = (tr[u].l + tr[u].r) >> 1;
  if (l <= mid) {
    Modify(ls(u), l, r, val);
  }
  if (r > mid) {
    Modify(rs(u), l, r, val);
  }
  PushUp(u);
}

ll QueryPoint(ll u, ll x) {
  if (tr[u].l == tr[u].r) {
    return tr[u].mn;
  }
  Pushdown(u);
  ll mid = (tr[u].l + tr[u].r) >> 1;
  if (x <= mid) {
    return QueryPoint(ls(u), x);
  } else {
    return QueryPoint(rs(u), x);
  }
}

// 找值为 v 的最左位置 L
ll GetL(ll v) {
  ll l = 1, r = mxh, res = -1;
  for (ll mid; l <= r; ) {
    mid = (l + r) >> 1;
    if (QueryPoint(1, mid) <= v) {
      res = mid;
      r = mid - 1;
    } else {
      l = mid + 1;
    }
  }
  return res;
}

// 找值为 v 的最右位置 R
ll GetR(ll v) {
  ll l = 1, r = mxh, res = -1;
  for (ll mid; l <= r; ) {
    mid = (l + r) >> 1;
    if (QueryPoint(1, mid) >= v) {
      res = mid;
      l = mid + 1;
    } else {
      r = mid - 1;
    }
  }
  return res;
}

int main() {
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n;
  for (int i = 1; i <= n; ++ i) {
    cin >> a[i].h >> a[i].k;
    mxh = max(mxh, a[i].h);
  }
  sort(a + 1, a + 1 + n);
  Build(1, 1, mxh);
  for (ll i = 1, H, K, p, v, L, R, rem; i <= n; ++ i) {
    H = a[i].h, K = a[i].k;
    // 找第 p = H - K + 1 个位置的值 v
    p = H - K + 1;
    v = QueryPoint(1, p);
    // 外部二分找到值为 v 的区间 [L, R]
    L = GetL(v), R = GetR(v);
    // 边界截断
    L = max(L, 1LL), R = min(R, H);
    // 后缀部分：[R+1, H] 加 1
    Modify(1, R + 1, H, 1);
    // 前缀部分：还剩 rem 个帆，从 L 开始加
    rem = K - (H - R);
    if (rem > 0) {
      Modify(1, L, L + rem - 1, 1);
    }
  }
  for (ll i = 1, c; i <= mxh; ++ i) {
    c = QueryPoint(1, i);
    ans += c * (c - 1) / 2;
  }
  cout << ans << '\n';
  return 0;
}
```
