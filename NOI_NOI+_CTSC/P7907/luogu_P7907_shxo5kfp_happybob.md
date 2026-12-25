小清新数据结构。

范围这么大，没有强制在线。猜测可能是扫描线。

离线后对 $r$ 做扫描线，从左扫到右，同时动态维护 $v_i$ 表示若 $l=i$，最短的合法前缀为 $[l,v_l]$。当 $r \leftarrow r+1$ 时，只需要考虑 $a_{r+1}$ 最后一次出现位置即可。

考虑怎么处理询问。对于每个询问 $[l,r]$，将其挂在右端点上。考虑设 $x$ 为最大的左端点使得 $[l,r]$ 和 $[x,r]$ 中出现的数个数相同。那么答案应该为 $\min \limits_{i=l}^x v_i-i+1$。

对于 $v_i-i+1$ 的维护容易变成区间覆盖等差数列，求区间最小值。使用线段树维护即可。对于寻找 $x$ 的操作，可以用另一棵线段树维护区间颜色数，在上面二分。但是常数比较大。考虑使用并查集维护这个东西。具体地，对于并查集上每个一点，其森林的根就是其对应的 $x$。$r$ 向右移动等价与将 $lst_{a_{r+1}}$ 与 $lst_{a_{r+1}}+1$ 合并。这两种做法复杂度都是 $O(n \log n)$ 的，但后者常数明显更小，可以通过。而前者则有些压力。

代码：


```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <string>
#include <vector>
#include <queue>
#include <map>
#include <array>
#include <set>
using namespace std;

#define int unsigned

const int N = 2e6 + 5, INF = 1e9;

int n, q;
int a[N], ans[N];
basic_string<int> qry[N];
int l[N], r[N];

class SegmentTree
{
public:
	struct Node
	{
		int l, r, st, minn;
	}tr[N << 2];
#define pushup(u) tr[u].minn = min(tr[u << 1].minn, tr[u << 1 | 1].minn);
#define pushcover(u,x)	tr[u].st = x,tr[u].minn = x - tr[u].r;
#define pushdown(u) \
		if (tr[u].st) \
		{ \
			pushcover(u << 1, tr[u].st); \
			pushcover(u << 1 | 1, tr[u].st); \
			tr[u].st = 0; \
		}
	const void build(int u, int l, int r) noexcept
	{
		tr[u].l = l, tr[u].r = r, tr[u].minn = INF;
		if (l == r) return;
		int mid = l + r >> 1;
		build(u << 1, l, mid);
		build(u << 1 | 1, mid + 1, r);
		pushup(u);
	}
	const void updatecov(int u, const int& l, const int& r, int c) noexcept
	{
		if (tr[u].l >= l and tr[u].r <= r)
		{
			pushcover(u, c);
			return;
		}
		pushdown(u);
		int mid = tr[u].l + tr[u].r >> 1;
		(l <= mid ? updatecov(u << 1, l, r, c) : (void)0);
		(r > mid ? updatecov(u << 1 | 1, l, r, c) : (void)0);
		pushup(u);
	}
	const int query(int u, const int& l, const int& r) noexcept
	{
		if (tr[u].l >= l and tr[u].r <= r) return tr[u].minn;
		pushdown(u);
		int mid(tr[u].l + tr[u].r >> 1), res(INF);
		(l <= mid ? res = query(u << 1, l, r) : 0);
		(r > mid ? res = min(res, query(u << 1 | 1, l, r)) : 0);
		return res;
	}
#undef pushdown
#undef pushup
}s1;

int ls[N];

static char buf[1000000], * p1 = buf, * p2 = buf, obuf[1000000], * p3 = obuf;
#define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,1000000,stdin),p1==p2)?EOF:*p1++
#define putchar(x) (p3-obuf<1000000)?(*p3++=x):(fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=x)
static char cc[20];

inline void read(int& x)
{
	char c(getchar());
	while (c < '0' || c > '9') { c = getchar(); }
	while (c >= '0' && c <= '9') x = (x << 3) + (x << 1) + (c ^ 48), c = getchar();
}

inline void write(int& x)
{
	int len = 0;
	while (x) cc[len++] = x % 10 + '0', x /= 10;
	while (len--) putchar(cc[len]);
}

class Union_Find
{
public:
	int fa[N];
	void Init()
	{
		for (int i = 0; i < N; i++) fa[i] = i;
	}
	int find(int u)
	{
		return (fa[u] == u ? u : fa[u] = find(fa[u]));
	}
	void merge(int u, int v)
	{
		fa[find(u)] = find(v);
	}
}uf;

auto main() -> signed
{
	read(n);
	for (int i = 1; i <= n; i++) read(a[i]);
	read(q);
	for (int i = 1; i <= q; i++)
	{
		read(l[i]);
		read(r[i]);
		qry[r[i]] += i;
	}
	s1.build(1, 1, n);
	uf.Init();
	for (int i = 1; i <= n; i++)
	{
		int pos(ls[a[i]] + 1);
		s1.updatecov(1, pos, i, i + 1);
		if (ls[a[i]]) uf.merge(ls[a[i]], ls[a[i]] + 1);
		ls[a[i]] = i;
		for (auto& j : qry[i])
		{
			int L = l[j];
			int pos = uf.find(L);
			ans[j] = s1.query(1, L, pos);
		}
	}
	for (int i = 1; i <= q; i++)
	{
		write(ans[i]);
		putchar('\n');
	}
	fwrite(obuf, p3 - obuf, 1, stdout);
	return 0;
}
```
