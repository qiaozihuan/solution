套路题。

不难发现对于一个右端点，它与所有左端点构成的区间，一定存在一个左端点满足其左边的都不合法，右边包括它的都合法。并且，当我们将右端点右移的时候，由于新加入了一条边，不可能使得环减少，所以必然不会使得这个左端点左移。这个优良的性质让我们可以实现双指针来快速找到所有合法区间。

支持加删边，查询两个点是否已经联通，这个过程很明显可以用动态树维护。现在剩下的问题在于如何快速计算答案。

考虑到，一个合法区间造成的贡献会使得区间内部所有点值加一，这个可以用差分维护。但我们要同时加入一堆区间，这些区间满足左端点连续，右端点相同，二维差分即可。

时间复杂度 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
#define N 400010
#define nt(x) (son[fa[x]][0] == x || son[fa[x]][1] == x)
#define chk(x) (son[fa[x]][1] == x)
using namespace std;
int	n;
int son[N][2], fa[N], tag[N];
int u[N], v[N], p[N], cnt;
long long ans[N];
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
void pd(const int& x)
{
	if (nt(x)) pd(fa[x]);
	pud(x);
}
inline void rtt(const int& x)
{
	int f = fa[x]; int g = fa[f]; bool op = chk(x);
	fa[x] = g; if (nt(f)) son[g][chk(f)] = x;
	son[f][op] = son[x][op ^ 1]; if (son[x][op ^ 1]) fa[son[x][op ^ 1]] = f;
	son[x][op ^ 1] = f; fa[f] = x;
}
inline void splay(const int& x)
{
	pd(x);
	for (int f; f = fa[x], nt(x); rtt(x))
		if (nt(f))
			rtt(chk(x) == chk(f) ? f : x);
}
inline void acc(int x)
{
	for (int y = 0; x; x = fa[y = x])
		splay(x), son[x][1] = y;
}
inline void mkrt(const int& x) { acc(x); splay(x); rev(x); }
inline int fdrt(int x)
{
	acc(x); splay(x);
	while (son[x][0]) pud(x), x = son[x][0];
	splay(x);
	return x;
}
inline bool lnk(int x, int y)
{
	mkrt(x);
	if (fdrt(y) == x) return 0;
	fa[x] = y;
	return 1;
}
inline void cut(int x, int y)
{
	mkrt(x);
	assert(fdrt(y) == x && fa[y] == x && !son[y][0]);
	son[x][1] = fa[y] = 0;
}
int main()
{
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> u[i] >> v[i], p[i] = u[i], p[i + n] = v[i];
	sort(p + 1, p + 1 + n + n), cnt = unique(p + 1, p + 1 + n + n) - p - 1;
	for (int i = 1; i <= n; i++) u[i] = lower_bound(p + 1, p + 1 + cnt, u[i]) - p, v[i] = lower_bound(p + 1, p + 1 + cnt, v[i]) - p;
	int p = 1;
	for (int i = 1; i <= n; i++)
	{
		while (!lnk(u[i], v[i])) cut(u[p], v[p]), p++;
		ans[1]++, ans[p]--, ans[i + 1] -= p - 1, ans[i + 2] += p - 1;
	}
	for (int i = 1; i <= n; i++) ans[i] += ans[i - 1];
	for (int i = 1; i <= n; i++) ans[i] += ans[i - 1];
	for (int i = 1; i <= n; i++) cout << ans[i] << ' ';
	return 0;
}
```
