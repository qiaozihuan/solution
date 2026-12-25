### 题意概述
求最小区间点覆盖并求方案数。

### 解题思路
第一问是很典的贪心问题，但是要求方案数这就不得不放弃贪心了。所以我们考虑 dp。

考虑设 $f_i$ 表示对于 $[1,i]$ 的车站全都覆盖的最小查票数，$g_i$ 表示 $[1,i]$ 的车站全都覆盖且检票最少的方案数。那么考虑怎么转移，发现是从 $i-1$ 到对于右端点 $\le i$ 的最大左端点中 $f$ 的最小值加 1，直接转移就是 $\mathcal{O}(m^2)$ 的，离散化后就变成了 $\mathcal{O}(n^2)$。方案数就是对于转移区间内的点的 $f_j+1=f_i$，把 $g_i$ 加上 $g_j$。注意到离散化之后一个点其实是一段点，只是意义相同，所以要乘上这一段的贡献。

发现转移的过程形如单点修改，区间查询，线段树维护即可，复杂度 $\mathcal{O}(n\log n)$。可以用单调队列优化是的常数更加优秀，然而我并没有写。

### 代码部分
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 5, mod = 1e9 + 7;
int T, m, n, p[N << 1], t;
struct node{int l, r;}a[N];
bool cmp (node a, node b)
	{return a.r == b.r ? a.l < b.l : a.r < b.r;}
struct Node
{
	int f, g;
	const Node operator + (const Node b) const
		{return f == b.f ? Node{f, (g + b.g) % mod} : f < b.f ? Node{f, g} : b;}
};
struct SegmentTree
{
	#define ls(x) (x << 1)
	#define rs(x) (x << 1 | 1)
	Node t[N << 3];
    void pushup (int x)
        {t[x] = t[ls (x)] + t[rs (x)];}
    void update (int x, int l, int r, int p, Node d)
    {
        if (l == r)
            return t[x] = d, void ();
        int mid = l + r >> 1;
        if (p <= mid)
            update (ls (x), l, mid, p, d);
        else
            update (rs (x), mid + 1, r, p, d);
        pushup (x);
    }
    Node query (int x, int l, int r, int L, int R)
    {
        if (L <= l && r <= R)
            return t[x];
        int mid = l + r >> 1;
		Node res = {1000000000, 0};
		if (L <= mid)
            res = res + query (ls (x), l, mid, L, R);
        if (mid < R)
            res = res + query (rs (x), mid + 1, r, L, R);
        return res;
    }
}tr;
void solve ()
{
	t = 0;
	cin >> m >> n;
	for (int i = 1; i <= n; ++ i)
		cin >> a[i].l >> a[i].r,
		p[++ t] = a[i].l,
		p[++ t] = a[i].r;
	p[++ t] = 0;
	p[++ t] = m;
	sort (p + 1, p + t + 1);
	t = unique (p + 1, p + t + 1) - p - 1;
	for (int i = 1; i <= n; ++ i)
		a[i].l = lower_bound (p + 1, p + t + 1, a[i].l) - p,
		a[i].r = lower_bound (p + 1, p + t + 1, a[i].r) - p - 1;
	sort (a + 1, a + n + 1, cmp);
	for (int i = 1; i <= t; ++ i)
        tr.update (1, 1, t, i, Node{1000000000, 0});
    tr.update (1, 1, t, 1, {0, 1});
	int L = 1, j = 1;
    for (int i = 2; i < t; ++ i)
    {
        Node tmp = tr.query (1, 1, t, L, i - 1);
        ++ tmp.f;
        tmp.g = 1ll * tmp.g * (p[i + 1] - p[i]) % mod;
        tr.update (1, 1, t, i, tmp);
		while (a[j].r == i && j <= n)
			L = max (L, a[j ++].l);
    }
    Node tmp = tr.query (1, 1, t, L, t - 1);
    cout << tmp.f << ' ' << tmp.g << '\n';
}
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0);
	cin >> T;
	while (T --)
		solve ();
	return 0;
}
```
