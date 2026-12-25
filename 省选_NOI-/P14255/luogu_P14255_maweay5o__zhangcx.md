根号做法。

一个比较容易发现的是每次操作后对于一个始发站 $i$ 它可以到达的终点站一定在 $[x,n]$ 的 区间内，不妨设 $x=ed_i$。

考虑操作一在干什么，其实就是区间 $[l,r]$ 的列车全部停运，即对于每个 $ed_i\gets\max\{ed_i,r+1\}$，其中 $i \in  [l, r]$。而操作二则是求 $ans = \min_{i=1}^{l}p_{\max\{ed_i,y\}} - p_i$。

初始时我们将 $ed_i$ 设为 $i$。

接下来就是分块维护 $ed$ 和 $ans$。

首先你会发现 $ed$ 是单调不降的。我是人类智慧出来的，后来想想证明，就是画出函数图像可以得证。

然后尝试把上述式子中的 $\max$ 去掉，由于单调性，我们可以二分出分界 $x$。对于操作一，就变成将 $i \in [x, r]$ 的 $ed_i$ 推平；对于操作二，变为 $ans\gets\min\{\min_{i=l}^{x-1}p_y-p_i,\min_{i=x}^{r}p_{ed_i} - p_i\}$，即 $ans\gets\min\{p_y-p_{x-1},\min_{i=x}^{r}p_{ed_i}-p_i\}$。

我们用分块维护区间推平和区间求 $\min_{i}p_{ed_i}-p_i$。

实现较为简单，就是维护懒标记 $tag_i$ 表示整个块赋值操作，$mn_i$ 表示区间中 $p_{ed_j} - p_j$ 的最小值。

赛时单块修改时忘记修改 $mn_i$ 的值然后写挂了，悲。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long int
#define mem(a, b) memset(a, b, sizeof(a))
const int N = 1e5 + 5, inf = 2e18;
int n, m, p[N];
namespace block {
    // a[i]表示以i为始发站可以到达的最近终点站
    // 也就是说此时从i发车可以到达的站点一定>=a[i]
    int a[N], s[N], tag[N], id[N];
    int st[N], ed[N], mn[N], tot;
    int geted(int i) { return (tag[id[i]] != -1) ? tag[id[i]] : a[i]; }
    void calcmin(int i) {
        mn[i] = inf;
        for (int j = st[i]; j <= ed[i]; j++) mn[i] = min(mn[i], s[j]);
    }
    void build() {
        mem(a, 0), mem(s, 0), mem(tag, -1), mem(id, 0);
        mem(st, 0), mem(ed, 0), mem(mn, 0), tot = 0;
        for (int i = 1; i <= n; i++) a[i] = i, s[i] = 0;
        int sq = sqrt(n);
        for (int i = 1; i <= n; ) {
            ++tot, st[tot] = ed[tot] = i, tag[tot] = -1;
            for (int j = 1; i <= n && j <= sq; j++, i++)
                id[i] = tot, ed[tot] = i;
            calcmin(tot);
        }
    }
    void pushdown(int i) {
        if (tag[i] == -1) return;
        for (int j = st[i]; j <= ed[i]; j++)
            a[j] = tag[i], s[j] = p[tag[i]] - p[j];
        calcmin(i), tag[i] = -1;
    }
    void assign(int l, int r, int v) { // a[i] <- v
        if (r < l) return;
        int lid = id[l], rid = id[r];
        pushdown(lid), pushdown(rid);
        if (lid == rid) {
            for (int i = l; i <= r; i++) a[i] = v, s[i] = p[v] - p[i];
            return calcmin(lid); // !!!!!!缺这一行会少84pts
        }
        for (int i = l; id[i] == lid; i++) a[i] = v, s[i] = p[v] - p[i];
        calcmin(lid);
        for (int i = lid + 1; i <= rid - 1; i++) tag[i] = v, mn[i] = p[v] - p[ed[i]];
        for (int i = r; id[i] == rid; i--) a[i] = v, s[i] = p[v] - p[i];
        calcmin(rid);
    }
    void upd(int l, int r, int v) { // a[i] = max(a[i], v)
        int ll = l, rr = r, pos = l - 1;
        while (l <= r) {
            int mid = l + r >> 1;
            if (geted(mid) <= v) l = mid + 1, pos = mid;
            else r = mid - 1;
        }
        assign(ll, pos, v);
    }
    int getmin(int l, int r) { // find min{p[a[x]] - p[x]}
        if (r < l) return inf;
        int lid = id[l], rid = id[r], res = inf;
        pushdown(lid), pushdown(rid);
        if (lid == rid) {
            for (int i = l; i <= r; i++) res = min(res, s[i]);
            return res;
        }
        for (int i = l; id[i] == lid; i++) res = min(res, s[i]);
        for (int i = lid + 1 ; i <= rid - 1; i++) res = min(res, mn[i]);
        for (int i = r; id[i] == rid; i--) res = min(res, s[i]);
        return res;
    }
};
main() {
    ios::sync_with_stdio(0), cin.tie(0);
    int t;
    for (cin >> t; t; t--) {
        mem(p, 0);
        cin >> n >> m;
        for (int i = 1; i <= n; i++) cin >> p[i];
        p[n + 1] = inf, p[0] = -inf;
        block::build();
        for (int i = 1; i <= m; i++) {
            int op, x, y; cin >> op >> x >> y;
            if (op == 1) {
                block::upd(x, y, y + 1);
            } else {
                int ans = inf, l = 1, r = x, pos = 0;
                while (l <= r) {
                    int mid = l + r >> 1;
                    if (block::geted(mid) <= y) l = mid + 1, pos = mid;
                    else r = mid - 1;
                }
                if (pos) ans = min(ans, p[y] - p[pos]);
                pos++;
                ans = min(ans, block::getmin(pos, x));
                if (ans >= 1e17) ans = -1;
                cout << ans << '\n';
            }
        }
    }
    return 0;
}
```
