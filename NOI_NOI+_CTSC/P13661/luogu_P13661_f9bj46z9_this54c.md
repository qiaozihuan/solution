简化题面：给定 $n$ 的点 $m$ 条边，$q$ 次询问 $l$ 与 $r$，有多少区间 $[x,y]$ 满足 $l \le x \le y \le r$ 且这段区间内的边之间不构成环。

对于区间询问满足条件的子区间个数这类问题，我们可以考虑固定左端点或右端点计算贡献。

对于一个右端点 $x$，一直向左加边直到第一次出环时的位置设为 $pre_x$，很显然所有在 $pre_x$ 左边的点（包括其本身）都不合法，右边的点都合法。

再者，我们发现对于区间 $(pre_{x-1},x-1]$，扩展到 $x$ 时，由于我们新增了一条边，所以 $pre_x$ 相对于 $pre_{x-1}$ 一定不会减少，即 $pre$ 数组单调不减。

不难得出，对于一次询问，答案为 $\sum_{i=l}^{r}i-\max(pre_i,l-1)$，考虑如何把这个 $\max$ 拆掉。

由于前文已经证明 $pre$ 数组单调不减，我们可以分为两段计算贡献，这里先排除掉 $pre_r \le l$ 的情况（很显然这种情况直接输出 $\frac{(r-l+1)(r-l+2)}{2}$ 即可）。

定义 $p$ 为 $pre$ 数组中第一个大于 $l-1$ 的下标。

对于 $[l,p)$，这段区间内所有 $pre$ 的值都小于等于 $l-1$，对 $\max$ 的贡献显然就是 $(p-l)(l-1)$。

对于 $[p,r]$，这段区间内所有 $pre$ 的值都大于 $l-1$，对 $\max$ 的贡献用前缀和统计即可。

至于 $pre$ 数组怎么求出来，我们已经讲解了 $pre$ 数组的递推证明单调不减，所以我们需要一个数据结构支持维护森林动态加边，删边，查询联通性，LCT 即可。

```cpp
#include <bits/stdc++.h>
#define N 100010
#define nt(x) (x == son[fa[x]][0] || x == son[fa[x]][1])
#define chk(x) (x == son[fa[x]][1])
using namespace std;
int son[N][2], fa[N], tag[N];
inline void rev(const int& x) { swap(son[x][0], son[x][1]); tag[x] ^= 1; }
inline void pud(const int& x)
{
	if (tag[x])
	{
		if (son[x][0]) rev(son[x][0]);
		if (son[x][1]) rev(son[x][1]);
		tag[x] = 0;
	}
}
inline void pd(const int& x)
{
	if (nt(x)) pd(fa[x]);
	pud(x);
}
inline void rtt(const int& x)
{
	int f = fa[x]; int g = fa[f]; bool op = chk(x);
	fa[x] = g; if (nt(f)) son[g][chk(f)] = x;
	son[f][op] = son[x][op ^ 1]; if (son[x][op ^ 1]) fa[son[x][op ^ 1]] = f;
	son[x][op ^ 1] = f, fa[f] = x;
}
inline void splay(const int& x)
{
	pd(x);
	for (int f; f = fa[x], nt(x); rtt(x))
		if (nt(f))
			rtt(chk(x) == chk(f) ? f : x);
}
inline void aces(int x)
{
	for (int y = 0; x; x = fa[y = x])
		splay(x), son[x][1] = y;
}
inline void mk(const int& x)
{
	aces(x); splay(x); rev(x);
}
inline int fd(int x)
{
	aces(x); splay(x);
	while (son[x][0]) pud(x), x = son[x][0];
	splay(x);
	return x;
}
inline void lnk(int x, int y)
{
	mk(x);
	assert(fd(y) != x);
	fa[x] = y;
}
inline void cut(int x, int y)
{
	mk(x);
	if (fd(y) == x && fa[y] == x && !son[y][0]) fa[y] = son[x][1] = 0;
	else assert(1);
}
int n, m, q;
int x[N], y[N];
int pre[N];
long long sum[N];
int main()
{
	cin >> n >> m;
	for (int i = 1; i <= m; i++) cin >> x[i] >> y[i];
	lnk(x[1], y[1]);
	pre[1] = sum[1] = 1;
	for (int i = 2; i <= m; i++)
	{
		pre[i] = pre[i - 1];
		while (mk(x[i]), fd(y[i]) == x[i]) cut(x[pre[i]], y[pre[i]]), pre[i]++;
		lnk(x[i], y[i]);
		sum[i] = sum[i - 1] + i - pre[i] + 1;
	}
	static int l, r, p;
	cin >> q;
	while (q--)
	{
		cin >> l >> r;
		if (pre[r] <= l) cout << (long long)(r - l + 1) * (r - l + 2) / 2 << '\n';
		else p = lower_bound(pre + 1, pre + 1 + m, l) - pre, cout << (long long)(p - l) * (p - l + 1) / 2 + sum[r] - sum[p - 1] << '\n';
	}
	return 0;
}
```
