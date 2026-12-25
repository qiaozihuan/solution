## 思路
套路的把区间拍到二维平面上，问题转化为从 $(1,n)$ 出发每次下走或右走走到 $y=x$，最小化经过的所有点的最大最小值之差。

初始我想到的是将所有点排序并双指针，并查集实时维护联通性的做法，但这是错的，因为可撤销并查集只能撤销栈顶操作。

那我们就先只维护一条极端路径（只向下），每次选择路径中权值最小的节点钦定我们不会经过这个点，于是就可以得到新的路径，因为点数是 $O(n^2)$ 的，所以这个做法是 $O(n^2 \log n)$ 的，已经可以获得 60pts。

接下来我们尝试缩小点集，可以发现 $(1,n)$ 是必须经过的，设其权值为 $w$，则我们在选择极端路径时可以不只向下，如果当前向右后权值仍 $\le w$，因为权值是单调的，再往下走只会使最小值更小，所以我们选择向右走是优的。

于是我们就得到了新的下极端路径，同理还可以得到上极端路径。

分析其本质，我们就是在 $R=L+x$ 的直线上选择了权值最靠近 $mid$ 的两个点加入点集（直线上权值单调），因此总点数是 $2n$ 的，拎出点集后使用上面的做法就做完了，时间复杂度 $O(n \log n)$。

## 代码
注意精度问题。

```cpp
#include <bits/stdc++.h>
#define ll long long
#define ldb long double
#define pii pair<int, int>
#define pid pair<ldb, int>
#define st first
#define nd second
using namespace std;
const int N = 2e5 + 7, INF = 2e9;
int n, a[N], o[N], t[N];
ll qz[N];
pii p[N];
priority_queue<pid, vector<pid>, greater<pid>> qmn;
priority_queue<pid> qmx;
ldb mid, ans;
ldb get(ll l, ll r) {
    if (l < 1 || r > n || l > r)
        return -1;
    return (ldb)(qz[r] - qz[l - 1]) / (ldb)(r - l + 1) * 1.0;
}
bool cmp(int a, int b) {return get(p[a].st, p[a].nd) < get(p[b].st, p[b].nd);}
ldb query() {
    int u = qmn.top().nd;
    while (qmn.top().st != (get(p[u].st + o[u], p[u].nd + o[u])))
        qmn.pop(), u = qmn.top().nd;
    u = qmx.top().nd;
    while (qmx.top().st != (get(p[u].st + o[u], p[u].nd + o[u])))
        qmx.pop(), u = qmx.top().nd;
    return qmx.top().st - qmn.top().st;
}
int main() {
    cin >> n;
    for (int i = 1; i <= n; i ++)
        cin >> a[i], qz[i] = qz[i - 1] + a[i];
    mid = get(1, n);
    int l = 1, r = n;
    for (int i = 1; i <= n; i ++) {
        p[i] = {l, r}, t[i] = i;
        qmn.push({get(l, r), i});
        qmx.push({get(l, r), i});
        if (get(l + 1, r) <= mid)
            l ++;
        else
            r --;
    }
    ans = query();
    sort(t + 1, t + n + 1, cmp);
    for (int i = 1; i <= n; i ++) {
        int u = t[i];
        if (o[u] || get(p[u].st + 1, p[u].nd + 1) == -1)
            continue;
        int L = p[u].st, R = p[u].nd;
        o[u] = 1;
        qmn.push({get(L + 1, R + 1), u}), qmx.push({get(L + 1, R + 1), u});
        for (int j = u + 1; j <= n && !o[j] && p[j].st < p[u].st + 1; j ++) {
            o[j] = 1;
            L = p[j].st, R = p[j].nd;
            qmn.push({get(L + 1, R + 1), j}), qmx.push({get(L + 1, R + 1), j});
        }
        ans = min(ans, query());
    }
    printf("%.10Lf", ans);
    return 0;
}
```
