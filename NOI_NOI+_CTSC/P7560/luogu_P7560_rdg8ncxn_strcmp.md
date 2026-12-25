**题目大意：**

维护 $n$ 个序列，$m$ 次操作。每次在 $[l,\,r]$ 的序列末尾加 $k$ 个数字 $c$，或者在开头删去 $k$ 个数字（如果 $k$ 大于等于序列长度则删完），或者查询序列 $a$ 的第 $b$ 个位置的数字。

------------

提供一个题解里没有的树状数组上二分写法。

因为是单点查询，考虑扫描线，枚举 $1 \le i \le n$，回答第 $i$ 个序列上的询问。具体的，对于 $[l,\,r]$ 的加入和离开事件，我们差分成 $l$ 开始，到 $r + 1$ 结束的一段影响区间。

不妨先去掉离开事件。

$f_j$ 代表序列 $i$ 上的第 $j$ 次操作插入了 $f_j$ 个数，$g_j$ 代表第 $j$ 次操作插入的数。（如果第 $j$ 次操作不是插入则 $f_j = g_j = 0$）

在实现中我们开一个大小为 $m$ 的树状数组，每次把所有 $l = i$ 的加入给加进树状数组里，并撤回所有 $r = i - 1$ 的加入，下标为这些加入的出现时间，这是可以简单维护的。然后询问最大的 $k$ 使得 $(\sum^{k}_{j=1} f_j \ge b) \wedge k < t$，其中 $t$ 是当前询问的出现时间。此时 $g_k$ 为所求。

显然可以树状数组上二分维护 $f$，$g$ 开个数组就行了。

考虑有离开事件的情况。

我们发现只需要求出询问 $(a,\,b)$ 之前，$a$ 出去了多少个，然后 $b$ 加上这个数就行了。显然因为我们先进先出的操作顺序这不影响答案。

就是询问时间 $t$ 时，$a$ 序列出去了多少个。挂在询问上，枚举时间轴扫一遍即可。

那么每次就是区间加，区间减并对 $0$ 取 $\max$，单点查询。

Segment Tree Beats 可以搞，但是没必要，有一种巧妙的方法可以避免势能线段树。

具体的，线段树上结点 $(x,\,y)$ 代表这个区间要加上 $x$，并对 $y$ 取 $\max$。

那么我们发现，$(x',\,y')$ 下传到子节点 $(x,\,y)$ 这个标记时，会使得 $(x,\,y)$ 变成 $(x + x',\,\max(y + x',\,y'))$。

这样查询的时候可以一直查到叶子结点，然后返回叶子结点的标记即可。

时间复杂度是严格 $\Theta(n \log n)$ 的。

然后就做完了，注意一下有些细节，应该没有什么离谱的压行。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long int ll;
const int maxn = 2.5e5 + 10;
const ll inf = 114514191981052013LL;
using pll = pair<ll, ll>;
struct Q { int id; ll c, k; };
vector<Q> q[maxn]; ll d[2][maxn], ex[maxn], ans[maxn]; int n, m; ll C;
inline void add(int x, ll v, int o) { while (x <= 250010) d[o][x] += v, x += x & -x; }
inline ll qry(int x) {
    ll sum = 0;
    while (x) sum += d[1][x], x -= x & -x;
    return sum;
}
inline int kth(ll k, int top) {
    int p = 0; ll s = 0;
    for (int i = 20; i >= 0; i--) {
        int np = p + (1 << i);
        if (np <= top && s + d[0][np] < k) p = np, s += d[0][np];
    }
    return p + 1 > top ? m + 1 : p + 1;
}
struct Node { 
    ll a, b;
    Node() { b = -inf; }
    Node(ll c, ll d) { a = c, b = d; }
} t[maxn << 2];
#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
#define A(x) (t[x].a)
#define B(x) (t[x].b)
inline void pushdw(int x) {
    if (A(x) || B(x) > -inf) {
        t[ls(x)] = { A(ls(x)) + A(x), max(B(ls(x)) + A(x), B(x)) };
        t[rs(x)] = { A(rs(x)) + A(x), max(B(rs(x)) + A(x), B(x)) };
        A(x) = 0; B(x) = -inf;
    }
}
void sgtadd(int l, int r, int ml, int mr, ll LA, ll LB, int x) {
    if (ml <= l && r <= mr) { A(x) += LA; B(x) = max(B(x) + LA, LB); return; }
    int mid = l + r >> 1; pushdw(x);
    if (ml <= mid) sgtadd(l, mid, ml, mr, LA, LB, ls(x));
    if (mr > mid) sgtadd(mid + 1, r, ml, mr, LA, LB, rs(x));
}
ll sgtqry(int l, int r, int v, int x) {
    if (l == r) { return max(A(x), B(x)); }
    int mid = l + r >> 1; pushdw(x);
    if (v <= mid) return sgtqry(l, mid, v, ls(x));
    else return sgtqry(mid + 1, r, v, rs(x));
}
int o[maxn], l[maxn], r[maxn]; ll c[maxn], k[maxn];
void input() {
    scanf("%d%lld%d", &n, &C, &m); c[m + 1] = inf;
    for (int i = 1; i <= m; i++) {
        scanf("%d", &o[i]);
        switch (o[i]) {
        case 1:
            scanf("%d%d%lld%lld", &l[i], &r[i], &c[i], &k[i]);
            q[l[i]].push_back({ i, c[i], k[i] });
            q[r[i] + 1].push_back({ i, 0, -k[i] });
            break;
            // k >= 1
        case 2:
            scanf("%d%d%lld", &l[i], &r[i], &k[i]);
            break;
        default:
            scanf("%d%lld", &l[i], &c[i]);
            q[l[i]].push_back({ i, c[i], 0 });
            break;
        }
    }
    for (int i = 1; i <= m; i++) {
        if (o[i] == 1 || o[i] == 2) {
            if (o[i] == 1) add(l[i], k[i], 1), add(r[i] + 1, -k[i], 1);
            sgtadd(1, n, l[i], r[i], o[i] == 1 ? k[i] : -k[i], o[i] == 2 ? 0 : -inf, 1);
        }
        else ex[i] = qry(l[i]) - sgtqry(1, n, l[i], 1);
    }
}
void solve() {
    for (int i = 1; i <= n; i++) 
        for (auto x : q[i]) x.k ? add(x.id, x.k, 0), 0 : ans[x.id] = c[kth(x.c + ex[x.id], x.id - 1)], 0;
    for (int i = 1; i <= m; i++) if (ans[i]) ans[i] < inf ? printf("%lld\n", ans[i]) : puts("0");
}
int main() {
    input();
    solve();
    return 0;
}
```
