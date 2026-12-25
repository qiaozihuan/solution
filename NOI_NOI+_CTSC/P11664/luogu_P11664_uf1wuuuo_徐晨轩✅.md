容易观察到一个引理：

* 当且仅当通票可以乘坐的缆车的终点集合为 $\left\{2,3,\cdots,n\right\}$ 时符合题意。

> 证明：
> 
> * 充分性：如果终点是 $2$，则这条路线一定是 $1 \to 2$，则 $2$ 是可达的。而如果 $2 \sim k$ 是可达的，且终点集合中包含 $k+1$，则这个终点所对应起点必定在 $1 \sim k$ 中，故 $k+1$ 也是可达的。
> * 必要性：如果终点集合中不包含 $2 \sim n$ 中的某个点，则这个点显然是不可达的。

有了这个引理之后，我们就可以只考虑每一条线路的终点了。考虑怎么判断通票 $(l,r)$ 是否**不**合法。

不难注意到，不合法的充要条件是：

* 有一个终点所对应的公司集合中，存在相邻的两个元素 $l', r'$，且 $l'<l, r'>r$。

以样例举例，终点 $4$ 所对应的公司集合为 $\left\{2,7,8\right\}$，对于 $(l,r)=(3,4)$，存在 $l'=2<l, r'=7>r$，故通票 $(3,4)$ 不合法。同时易证如果 $(l,r)$ 不合法，则所有满足 $l' \ge l, r' \le r$ 的 $(l',r')$ 都不合法。

将不合法的极大区间预处理（可以证明这样的区间只有不超过 $N$ 个），问题可以转换如下：

> 给定一些区间 $[l_i,r_i]$，询问：给定 $l,r,x$，求是否存在 $l', r'$，使得 $[l',r']$ 不是任何给定的区间的子区间，且 $|l'-l|+|r'-r|\le x$。

将这些区间按左端点排序，由于这些区间是极大区间，则右端点也有序。询问时，二分第一个 $r_i \ge r$ 的区间，编号记为 $lp$，和最后一个 $l_i \le l$ 的区间，编号记为 $rp$。有如下几种定出 $l', r'$ 的方案：

* 仅将 $l$ 左移，即 $l'<l, r'=r$。
* 仅将 $r$ 右移，即 $l'=l, r'>r$。
* 将 $l$ 左移，$r$ 右移，即 $l'<l, r'>r$。

前两者是简单的，只需要调整之后的 $[l',r']$ 不是 $lp$ 和 $rp$ 的子区间即可。具体地，对于第一种情况，令 $l' = l_{lp} - 1$。对于第二种情况，令 $r' = r_{rp} + 1$。

下面考虑第三种情况。我们要保证调整之后的 $[l', r']$ 不是 $[lp, rp]$ 中任何区间的子区间。简单模拟后不难得出结论：对于任意 $lp \le i < rp$，令 $l' = l_{i+1} - 1, r' = r_i + 1$ 都满足条件。于是我们需要求出这些情况的最小值。写出式子：

$$
|l-l'|+|r-r'| = l-(l_{i+1}-1) + (r_i+1)-r = (r_i - l_{i+1})-r+l+2
$$

与 $i$ 有关的只有 $r_i-l_{i+1}$。使用 ST 表或线段树维护均可。注意考虑边界情况（即判掉 $r'>P$ 或 $l'<1$）。

参考代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 300005, M = 20;

template <class T, T (*op)(T, T)>
struct RMQ {
    T a[N][M];
    void build(int* w, int n) {
        for (int i = 1; i <= n; i++)
            a[i][0] = w[i];
        for (int j = 1; j <= 19; j++)
            for (int i = 1; i + (1 << j) - 1 <= n; i++)
                a[i][j] = op(a[i][j - 1], a[i + (1 << (j - 1))][j - 1]);
    }
    int query(int l, int r) {
        int k = __lg(r - l + 1);
        return op(a[l][k], a[r - (1 << k) + 1][k]);
    }
};

int min(int a, int b) { return a < b ? a : b; }

int n, m, p, q, mx, prel, w[N];
vector<int> mp[N];
vector<pair<int, int>> tmp, seg;
RMQ<int, min> rmq;

int main() {
    ios_base::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m >> p;
    for (int i = 1, a, b, c; i <= m; i++) {
        cin >> a >> b >> c;
        mp[b].push_back(c);
    }
    for (int x = 2; x <= n; x++) {
        auto& v = mp[x];
        v.push_back(0);
        v.push_back(p + 1);
        sort(v.begin(), v.end());
        for (int i = 0; i < v.size() - 1; i++) {
            if (v[i] + 1 <= v[i + 1] - 1)
                tmp.emplace_back(v[i] + 1, v[i + 1] - 1);
        }
    }
    sort(tmp.begin(), tmp.end());
    seg.emplace_back(0, 0);
    for (auto [l, r] : tmp) {
        if (r <= mx) continue;
        mx = r;
        if (l == prel) seg.pop_back();
        seg.emplace_back(l, r);
        prel = l;
    }
    seg.emplace_back(p + 1, p + 1);
    for (int i = 1; i < seg.size(); i++) {
        auto [l1, r1] = seg[i - 1];
        auto [l2, r2] = seg[i];
        if (r1 + 1 <= p && l2 - 1 >= 1) w[i] = r1 - l2;
        else w[i] = 2e9;
    }
    rmq.build(w, seg.size() - 1);
    cin >> q;
    while (q--) {
        int l, r, x;
        cin >> l >> r >> x;
        int lp = lower_bound(seg.begin(), seg.end(), make_pair(0, r), [](auto x, auto y){ return x.second < y.second; }) - seg.begin();
        int rp = lower_bound(seg.begin(), seg.end(), make_pair(l + 1, 0)) - seg.begin() - 1;
        if (lp > rp) cout << "Yes" << '\n';
        else {
            if (x == 0) cout << "No" << '\n';
            else {
                auto [l1, r1] = seg[lp];
                auto [l2, r2] = seg[rp];
                int mn = x + 1;
                if (r2 + 1 <= p) mn = min(mn, (r2 + 1) - r);
                if (l1 - 1 >= 1) mn = min(mn, l - (l1 - 1));
                if (lp < rp) mn = min(mn, rmq.query(lp + 1, rp) - r + l + 2);
                if (mn <= x) cout << "Yes" << '\n';
                else cout << "No" << '\n';
            }
        }
    }
    return 0;
}
```
