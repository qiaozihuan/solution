### 题目链接：[[BalticOI 2020 Day1] 小丑](https://www.luogu.com.cn/problem/P6684) / [Joker](https://www.luogu.com.cn/problem/CF1386C)
考虑将整个边的序列复制粘贴一遍，放在原序列的右侧。

这样，删除一个区间 $\left[l,r\right]$ 可以看作保留 $\left[r+1,n+l-1\right]$。

令 $R_i$ 表示以 $i$ 为左端点，右端点最左是多少才能使得这一个区间中的边组成一个奇环。

只要我们求出了所有的 $R$，对于每次查询，我们都可以 $O\left(1\right)$ 求解。

不难发现，$R$ 满足单调性，考虑整体二分。

令整体二分函数为 $solve\left(l,r,tl,tr\right)$，表示当前考虑左端点在 $\left[l,r\right]$ 中的情况，其 $R$ 的可能值在 $\left[tl,tr\right]$ 中。

在整体二分时，我们每次求出 $R_{mid}$，则函数可分解为 $solve\left(l,mid-1,tl,R_{mid}\right)$ 和 $solve\left(mid+1,r,R_{mid},tr\right)$。

问：如何求出 $R_{mid}$。

答：从 $mid$ 开始向后一直加边，用可撤销扩展域并查集维护，如果不会的话可以看 [[NOIP2010 提高组] 关押罪犯](https://www.luogu.com.cn/problem/P1525)。

但是，直接这么做的话复杂度冗余会很大。

当 $r\le tl$ 时，我们可以直接保留 $\left[r,tl\right]$，避免重复计算。

时间复杂度 $O\left(n\log^2 n\right)$。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

int read()
{
	int f = 1;
	char c = getchar();
	while (!isdigit(c))
	{
	    if (c == '-') f = -1;
	    c = getchar();
    }
	int x = 0;
	while (isdigit(c))
	{
		x = x * 10 + c - '0';
		c = getchar();
	}
	return x * f;
}

int buf[25];

void write(long long x)
{
	int p = 0;
	if (x < 0)
	{
	    putchar('-');
	    x = -x;
	}
	if (x == 0) putchar('0');
	else
	{
		while (x)
		{
			buf[++p] = x % 10;
			x /= 10;
		}
		for (int i = p; i >= 1; i--)
			putchar('0' + buf[i]);
	}
}

int n, m, q, cnt, fa[400005], u[400005], v[400005], R[400005], sz[400005];

struct node
{
	int x, y, num;
};

stack < node > s;

int search(int x)
{
	if (fa[x] == x) return x;
	return search(fa[x]);
}

void _merge(int x, int y)
{
	x = search(x);
	y = search(y);
	if (x == y) return;
	if (sz[x] < sz[y]) swap(x, y);
	fa[y] = x;
	sz[x] += sz[y];
	s.push({x, y, cnt});
}

int merge(int x, int y)
{
	cnt++;
	int xx = search(x);
	int yy = search(y);
	if (xx == yy) return 1;
	_merge(xx, y + n);
	_merge(x + n, yy);
	return 0;
}

void undo()
{
	if (s.empty())
	{
		cnt--;
		return;
	}
	node t = s.top();
	while (t.num == cnt)
	{
		s.pop();
		fa[t.y] = t.y;
		sz[t.x] -= sz[t.y];	
		if (s.empty()) break;
		t = s.top();
	}
	cnt--;
}

void solve(int l, int r, int tl, int tr)
{
	if (l > r || tl > tr) return;
	if (tl == tr)
	{
		for (int i = l; i <= r; i++)
			R[i] = tl;
		return;
	}
	int mid = (l + r) / 2;
	int t;
	for (t = mid; t <= tr; t++)
	{
		if (t == r + 1) t = max(t, tl);
		if (merge(u[t], v[t])) break;
	}
	R[mid] = t;
	for (; t >= tl && t >= mid; t--)
	{
		if (t == tl) t = min(t, r);
		undo();
	}
	solve(l, mid - 1, tl, R[mid]);
	for (t = mid; t <= r && t < tl; t++)
		undo();
	for (t = max(r + 1, tl); t <= R[mid] - 1; t++)
		merge(u[t], v[t]);
	solve(mid + 1, r, R[mid], tr);
	for (t = max(r + 1, tl); t <= R[mid] - 1; t++)
		undo();
}

int main()
{
	n = read(), m = read(), q = read();
	for (int i = 1; i <= 2 * n; i++)
	{
		fa[i] = i;
		sz[i] = 1;
	}
	for (int i = 1; i <= m; i++)
	{
		u[i] = read(), v[i] = read();
		u[i + m] = u[i];
		v[i + m] = v[i];
	}
	u[2 * m + 1] = v[2 * m + 1] = 1;
	solve(1, m + 1, 1, 2 * m + 1);	
	while (q--)
	{
		int l, r;
		l = read(), r = read();
		if (R[r + 1] <= m + l - 1) printf("YES\n");
		else printf("NO\n");
	}
	return 0;
}
```
