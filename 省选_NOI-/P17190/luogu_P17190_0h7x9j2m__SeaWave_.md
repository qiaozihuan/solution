## Description

给定 $N$ 个黑点和 $N$ 个白点与距离 $D$，按以下规则建边：

1. 对于颜色相同的点可以任意边的方向。
2. 对于颜色不同的点，若曼哈顿距离大于 $D$ 则建一条从白点到黑点的边，否则建一条从黑点到白点的边。

求由两种颜色组成的有向三元环的个数的最大值和最小值。

## Solution

首先我们看到曼哈顿距离，我们想到此时查询符合要求的点对范围是一个菱形，这无疑是令人 dan 疼的。然后我们很自然地能想到一个 trick：

> 曼哈顿距离转切比雪夫距离。

（不会的出门右转问 [OI-Wiki](https://oi-wiki.org/geometry/distance)）

这时候我们查询的范围就转化成了一个矩形。

现在问题转化为：

> 给定 $M$ 个异色点和一个查询点 $p$，求有几个点落在一定范围的矩形内。

对每个查询点 $p$ 都扫一遍，复杂度是 $O(N^2)$ 的，显然不可通过。

那么我们可以使用[扫描线](https://oi-wiki.org/geometry/scanning/)扫描 $x$ 轴，每扫到一个黑点就将其 $y$ 轴坐标扔进树状数组，将每个矩形的查询转化为 4 个前缀查询，最后简单容斥贡献即可。

那我们应该怎么算贡献呢？

::::success[贡献推导]

我们对每个同色点 $u$，定义：

$$ s(u)=|\{z\in \text{异色} \mid \operatorname{dist}(u,z) \le D\}| $$

我们称之为 点 $u$ 的异色“近邻”的数量。

对每个异色点 $z$，定义：

$$ t(z)=|\{u\in \text{同色} \mid \operatorname{dist}(u,z) \le D\}| $$

我们称之为 点 $z$ 的同色“近邻”的数量。

然后你会发现 $s(u)$ 和 $t(z)$ 其实是**等价**的。这点很重要，因为后面会用到。

现在，固定同色点 $u, v$，考虑异色点 $z$ 能否与 $u, v$ 构成美丽三角形。

不妨令 $A_u=[\operatorname{dist}(u,z) \le D], A_v=[\operatorname{dist}(v,z) \le D]$

若 $A_u = A_v$，两条异色边方向一致，无法形成环，此时贡献为 $0$。

若 $A_u \ne A_v$，恰有一种同色边方向能使三点成环，此时贡献为 $1$。

我们记 $k=|\{z \in \text{异色} \mid A_u = A_v = 1\}| = |S(u) \cap S(v)|$

表示同时与 $u,v$ 为异色“近邻”的点数。

若选择方向 $u \to v$，贡献为 $c_{u \to v} = s(u) - k$；
若选择方向 $v \to u$，贡献为 $c_{v \to u} = s(v) - k$。

记最大贡献为 `maxx`，最小贡献为 `minn`，则：

$$\mathrm{maxx} = \max(c_{u \to v},c_{v \to u}), \mathrm{minn} = \min(c_{u \to v},c_{v \to u})$$

对所有同色点对 $(u,v)$ 求和即可。


注意到 $\max(a,b) = \frac {a + b + |a - b|} {2}$，$\min(a,b) = \frac{a + b - |a - b|} {2}$，故对于一对白点 $(u,v)$有：

$$\max(c_{u \to v},c_{v \to u}) = \frac{s(u)+s(v) - 2 
\times k + |s(u)-s(v)|}{2}$$
$$\min(c_{u \to v},c_{v \to u}) = \frac{s(u) + s(v) - 2 \times k - |s(u)-s(v)|}{2}$$

现对所有白点对求和：

$$ \begin{aligned}
\sum_{u < v}\max &= \frac{1}{2} \left(\sum_{u < v}(s(u) + s(v)) - 2 \times \sum_{u < v}k + \sum_{u<v}|s(u)-s(v)| \right)
\end{aligned}$$

我们又知道 $\sum_{u < v}(s(u) + s(v)) = (N - 1)\times \sum_u s(u) = (N - 1) \times S $。

而 $\sum_{u<v}k = \sum_{u<v}|S(u)\cap S(v)|$，换个角度，黑点 $z$ 要从 $t(z)$ 个白点近邻中任选两个，所以每个黑点会被计算 $\binom{t(z)}{2}$ 次。故：

$$\sum_{u<v}k = \sum_{z\in \text{黑点}}\binom{t(z)}{2}$$

代入得：

$$
\begin{aligned}
\max_W &= \frac{1}{2}\left((N - 1) \times S - 2 \times \sum_z\binom{t(z)}{2} + \sum_{u<v}|s(u)-s(v)|\right)
\end{aligned}
$$

注意到 $\sum_z\binom{t(z)}{2} = \sum_z \frac{t(z)(t(z)-1)}{2}$，且 $\sum_z t(z) = S$，故：

$$
\begin{aligned}
(N - 1) \times S - 2 \times \sum_z\binom{t(z)}{2} &= (N - 1) \times S - \sum_z t(z)(t(z)-1) \\
&= (N - 1) \times S - \sum_z t(z)^2 + \sum_z t(z) \\
&= N\cdot S - \sum_z t(z)^2
\end{aligned}
$$

我们观察：$\mathrm{sum}_s = \sum_u s(u) \times (N-s(u)) = N\cdot S - \sum_u s(u)^2$ 即可得出：

$$W_{\max} = \frac{1}{2}\left(\sum_u s(u) \times (N-s(u)) + \sum_{u<v}|s(u)-s(v)|\right),W_{\min} = \frac{1}{2}\left(\sum_u s(u) \times (N-s(u)) - \sum_{u<v}|s(u)-s(v)|\right)$$

我们记 $\mathrm{sum}_t = \sum_i t(i) \times (N-t(i))$，$\mathrm{diff}_t = \sum_{i<j}|t(i)-t(j)|$，同理有：

$$B_{\max} = \frac{\mathrm{sum}_t + \mathrm{diff}_t}{2}, B_{\min} = \frac{\mathrm{sum}_t - \mathrm{diff}_t}{2}$$

$$W_{\max} = \frac{\mathrm{sum}_u + \mathrm{diff}_u}{2}, W_{\min} = \frac{\mathrm{sum}_u - \mathrm{diff}_u}{2}$$

那么就得出了 $\mathrm{ans}_{\min} = B_{\min} + W_{\min}, ans_{\max} = B_{\max} + W_{\max}$。

::::

经过以上分析，我们可以得出最终答案为：

$$ \mathrm{ans}_{\max} = \frac{\mathrm{sum}_s + \mathrm{sum}_t + \mathrm{diff}_s + \mathrm{diff}_t}{2},ans_{\min} = \frac{\mathrm{sum}_s + \mathrm{sum}_t - \mathrm{diff}_s - \mathrm{diff}_t}{2} $$

其中 $\mathrm{diff}_s = \sum_{i < j}|s(i) - s(j)|$ 和 $\mathrm{diff}_t = \sum_{i < j}|t(i) - t(j)|$，将 $s,t$ 排序后 $O(N)$ 计算就好啦。

::::success[Code]

```
#include <bits/stdc++.h>
#define lowbit(o) ((o) & (-o))

using namespace std;
using ll = long long;
const int N = 1e5 + 10;

struct Point {
  ll x, y;
};

struct Event {
  ll x, y, yy;
  int id, tp;
};

int n;
ll d;
Point wht[N], blk[N];
ll s[N], t[N];
vector < ll> ys;

class BIT {
private:
  int c[N << 2];
  int sz;
  int qry(int x) {
    int sum = 0;
    while (x) {
      sum += c[x];
      x -= lowbit(x);
    }
    return sum;
  }
public:
  void clear(int n) {
    sz = n;
    for (int i = 0; i <= sz; ++i)
      c[i] = 0;
  }
  void add(int x, int val) {
    while (x <= sz) {
      c[x] += val;
      x += lowbit(x);
    }
  }
  int query(int l, int r) {
    if (l > r) return 0;
    return qry(r) - qry(l - 1);
  }
} bit;

void init(Point &p) {
  ll x = p.x, y = p.y;
  p.x = x + y;
  p.y = x - y;
}

void sol(Point a[], Point b[], ll res[]) {
  vector < Event> eve;
  ys.clear();
  for (int i = 1; i <= n; ++i) {
    ll l = a[i].x - d, r = a[i].x + d;
    ll B = a[i].y - d, E = a[i].y + d;
    eve.push_back({l - 1, B, E, i, -1});
    eve.push_back({r, B, E, i, 1});
    ys.push_back(B);
    ys.push_back(E);
  }
  for (int i = 1; i <= n; ++i) {
    eve.push_back({b[i].x, b[i].y, 0, 0, 0});
    ys.push_back(b[i].y);
  }
  sort(ys.begin(), ys.end());
  ys.erase(unique(ys.begin(), ys.end()), ys.end());
  sort(eve.begin(), eve.end(), [](const Event &a, const Event &b) {
    return (a.x != b.x) ? (a.x < b.x) : ((a.tp == 0) > (b.tp == 0));
  });
  bit.clear(ys.size());
  for (const auto &e : eve) {
    if (e.tp == 0) {
      int y = lower_bound(ys.begin(), ys.end(), e.y) - ys.begin() + 1;
      bit.add(y, 1);
    } else {
      int l = lower_bound(ys.begin(), ys.end(), e.y) - ys.begin() + 1;
      int r = lower_bound(ys.begin(), ys.end(), e.yy) - ys.begin() + 1;
      res[e.id] += bit.query(l, r) * e.tp;
    }
  }
}

void solve() {
  fill(s + 1, s + n + 1, 0);
  fill(t + 1, t + n + 1, 0);
  for (int i = 1; i <= n; ++i) {
    cin >> wht[i].x >> wht[i].y;
    init(wht[i]);
  }
  for (int i = 1; i <= n; ++i) {
    cin >> blk[i].x >> blk[i].y;
    init(blk[i]);
  }
  sol(wht, blk, s);
  sol(blk, wht, t);
  // 白点
  ll sums = 0;
  for (int i = 1; i <= n; ++i)
    sums += s[i] * (n - s[i]);
  sort(s + 1, s + n + 1);
  ll ds = 0, pre = 0;
  for (int i = 1; i <= n; ++i) {
    ds += s[i] * (i - 1) - pre;
    pre += s[i];
  }
  ll mxwht = (sums + ds) / 2, mnwht = (sums - ds) / 2;
  // 黑点
  ll sumt = 0;
  for (int i = 1; i <= n; ++i)
    sumt += t[i] * (n - t[i]);
  sort(t + 1, t + n + 1);
  ll dt = 0; pre = 0;
  for (int i = 1; i <= n; ++i) {
      dt += t[i] * (i - 1) - pre;
      pre += t[i];
  }
  ll mxblk = (sumt + dt) / 2, mnblk = (sumt - dt) / 2;
  cout << mnwht + mnblk << ' ' << mxwht + mxblk << '\n';
}

int main() {
  while (cin >> n >> d)
    solve();
  return 0;
}
```
::::

本文章中的贡献推导部分借助人工智能优化了推理的逻辑链并查错，并保证自身贡献不小于人工智能贡献。
