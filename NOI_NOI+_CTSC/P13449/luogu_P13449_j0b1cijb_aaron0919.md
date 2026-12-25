# [P13449 [GCJ 2009 Finals] pin Perimeter の题解](https://www.luogu.com.cn/problem/P13449)

再次前来开荒。

## 题意

求平面最近点对，但是三个点。

## 分析

类似于平面最近点对，我们考虑人类智慧，随机旋转一个角度，发现最优解横坐标肯定不会离得很远。

你发现有一个小剪枝，就是根据两点间线段最短，所以说如果枚举的两点已经大于最优解的一半，那就跳过。

代码不放了。

---

上面是废话，因为我打的人类智慧只有 $5$ 分。

所以考虑正解。

还是类似于平面最近点对，考虑分治。

先按照横坐标排序，然后找到中位点，分成左右两半分别递归下去，只用计算跨过中位线的三角形即可。

你可能会说这样复杂度是 $T(n)=2T(n/2)+\Theta(n^3)$，会 T 飞的。

考虑优化，还是那个剪枝，我们可以把离中位线距离不大于左右两边答案的一半的点都拎出来，按纵坐标排序，用一个滑动窗口来优化。

你交一发发现等待 $30s$ 后竟然 AC 了。

~~此题解结。~~

## 证明

口胡的一个粗略证明，精细一点可以证明候选点个数 $\le6$，因为 too difficult 所以不写了。

以下简称左右两边最小三角形周长为 $C$，记 $p=\frac{C}{2}$，距离中位线不大于 $p$ 的点为候选候选点，位于滑动窗口的点记作候选点。

首先正确性显然。

那为什么复杂度是对的，我们尝试证明候选点的数量 $\le16$（极其保守的上界）。

首先候选点构成一个 $C\times p$ 的矩形，将矩形按边长 $\frac{p}{2}$ 划分为 $4\times2=8$ 个小正方形。

根据正方形内最大周长内接三角形的周长为 $2+\sqrt2$ 倍的正方形边长，如果存在 $\ge17$ 个候选点，根据鸽巢原理，则至少有 $3$ 个点落入一个正方形中，则一定能构成一个周长 $\le(2+\sqrt2)\frac{p}{2}<C$，所以这种情况一定会在中位线的同一侧在子问题中处理过，矛盾。

所以候选点数是 $O(1)$ 的，因为时限足够大，足以让我们忽略这个常数。

你猜 $30s$ 的时限是安慰谁的？

## 实现

没有什么要注意的。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using db = long double;
#define int ll

const int N = 1e6 + 10;
const int INF = 1e18;
const int pOD = 998244353;
using it2 = array<int, 2>;

int n;
it2 a[N];

db dis(const it2 &x, const it2 &y)
{
    db dx = x[0] - y[0], dy = x[1] - y[1];
    return sqrt(dx * dx + dy * dy);
}

db solve(int l, int r)
{
    if (r - l + 1 < 3)
    {
        return 4e9;
    }
    int mid = (l + r) / 2;
    db resl = solve(l, mid), resr = solve(mid + 1, r);
    db res = min(resl, resr);
    db half = res / 2, midx = (a[mid][0] + a[mid + 1][0]) / 2.;
    vector<it2> p;
    for (int i = l; i <= r; ++i)
    {
        if (fabs(a[i][0] - midx) <= half)
        {
            p.push_back(a[i]);
        }
    }
    sort(p.begin(), p.end(), [&](const it2 &x, const it2 &y)
         { return x[1] == y[1] ? x[0] < y[0] : x[1] < y[1]; });
    int siz = p.size();
    for (int i = 0, st = 0; i < siz; ++i)
    {
        while (st < i && (db)p[i][1] - p[st][1] > half)
        {
            ++st;
        }
        for (int j = st; j < i; ++j)
        {
            db disij = dis(p[i], p[j]);
            for (int k = st; k < j; ++k)
            {
                res = min(res, disij + dis(p[i], p[k]) + dis(p[j], p[k]));
            }
        }
    }
    return res;
}

signed main()
{
    cin.tie(0)->sync_with_stdio(false), cout.setf(ios::fixed), cout.precision(10);

    int T;
    cin >> T;
    for (int _ = 1; _ <= T; ++_)
    {
        cin >> n;
        for (int i = 1; i <= n; ++i)
        {
            cin >> a[i][0] >> a[i][1];
        }
        sort(a + 1, a + 1 + n);
        cout << "Case #" << _ << ": " << solve(1, n) << '\n';
    }

    return 0;
}
```
