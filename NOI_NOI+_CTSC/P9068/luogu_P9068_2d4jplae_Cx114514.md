记 $minpos_i$ 和 $maxpos_i$ 分别表示数字 $i$ 在序列中最早和最晚出现的位置。不难发现，数字 $x$ 和 $y$ 形成逆序对当且仅当 $x<y$ 且 $maxpos_x>minpos_y$ 或 $x>y$ 且 $minpos_x<maxpos_y$。

因此，当一个位置被修改时，相应的 $minpos$ 或 $maxpos$ 会被修改。把每次修改打上一个时间戳，这个时候就变成了三维偏序问题，可以用 cdq 分治解决。

具体地，我们将一个点存储为 $\left(type,w,t,k,x\right)$ 的结构，$type=1$ 或 $2$ 分别代表两种不同类型的点；$w=-1$ 或 $1$ 代表这个点是被加入还是删除；$t$ 代表这个点被加入或者删除的时间戳；$k$ 代表这个点的值；当 $type=1$ 时，$x$ 存储 $minpos_k$，否则存储 $maxpos_k$。

再考虑如何计算加入某个点或者修改某个点 $\left(type,w,t,k,x\right)$ 时，哪些点能对答案产生贡献：

- 当 $type=1$ 时，点 $\left(2,w',t',k',x'\right)$ 满足 $t'<t,k'<k,x'>x$。
- 当 $type=2$ 时，点 $\left(1,w',t',k',x'\right)$ 满足 $t'<t,k'>k,x'<x$。

统计答案的时候分类做两次即可，时间复杂度 $O\left(\left(n+q\right)\log^2\left(n+q\right)\right)$。

既卡时间又卡空间，只给 $ans$ 开 `long long` 即可，最后卡着 $1.00s$ 极限过了。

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

int buf[15];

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

int n, q, cnt, a[100005], minpos[100005], maxpos[100005], tree[100005];

long long ans[100005];

set < int > s[100005];

struct node
{
	int type, w, t, k, x;
} b[1000005], c[1000005];

bool cmp(node X, node Y)
{
	return X.k < Y.k;
}

int lowbit(int x)
{
	return x & -x;
}

void add(int u, int x)
{
	while (u <= n)
	{
		tree[u] += x;
		u += lowbit(u);
	}
}

int sum(int u)
{
	int res = 0;
	while (u)
	{
		res += tree[u];
		u -= lowbit(u);
	}
	return res;
}

void solve(int l, int r)
{
	if (l == r) return;
	int mid = (l + r) / 2;
	solve(l, mid);
	solve(mid + 1, r);
	sort(b + l, b + mid + 1, cmp);
	sort(b + mid + 1, b + r + 1, cmp);
	int p = l;
	for (int i = mid + 1; i <= r; i++)
	{
		if (b[i].type == 2) continue;
		while (p <= mid && b[p].k < b[i].k)
		{
			if (b[p].type == 2)	add(b[p].x, b[p].w);
			p++;
		}
		ans[b[i].t] += b[i].w * (sum(n) - sum(b[i].x));
	}
	for (int i = l; i < p; i++)
		if (b[i].type == 2)	add(b[i].x, -b[i].w);
	p = mid;
	for (int i = r; i > mid; i--)
	{
		if (b[i].type == 1) continue;
		while (p >= l && b[p].k > b[i].k)
		{
			if (b[p].type == 1) add(b[p].x, b[p].w);
			p--;
		}
		ans[b[i].t] += b[i].w * sum(b[i].x - 1);
	}
	for (int i = mid; i > p; i--)
		if (b[i].type == 1) add(b[i].x, -b[i].w);
	for (int i = l; i <= r; i++)
		b[i] = c[i];
}

int main()
{
	n = read();
	for (int i = 1; i <= n; i++)
	{
		a[i] = read();
		s[a[i]].insert(i);
	}
	for (int i = 1; i <= n; i++)
		if (s[i].size())
		{
			minpos[i] = *s[i].begin();
			maxpos[i] = *s[i].rbegin();
			b[++cnt] = {1, 1, 0, i, minpos[i]};
			b[++cnt] = {2, 1, 0, i, maxpos[i]};
		}
	q = read();
	for (int i = 1; i <= q; i++)
	{
		int x, y;
		x = read(), y = read();
		set < int > :: iterator it = s[a[x]].lower_bound(x);
		s[a[x]].erase(it);
		if (s[a[x]].size())
		{
			int minn = *s[a[x]].begin(), maxn = *s[a[x]].rbegin();
			if (minpos[a[x]] != minn)
			{
				b[++cnt] = {1, -1, i, a[x], minpos[a[x]]};
				b[++cnt] = {1, 1, i, a[x], minn};
				minpos[a[x]] = minn;
			}
			if (maxpos[a[x]] != maxn)
			{
				b[++cnt] = {2, -1, i, a[x], maxpos[a[x]]};
				b[++cnt] = {2, 1, i, a[x], maxn};
				maxpos[a[x]] = maxn;
			}
		}
		else
		{
			b[++cnt] = {1, -1, i, a[x], minpos[a[x]]};
			b[++cnt] = {2, -1, i, a[x], maxpos[a[x]]};
			minpos[a[x]] = maxpos[a[x]] = 0;
		}
		s[y].insert(x);
		int minn = *s[y].begin(), maxn = *s[y].rbegin();
		if (minpos[y])
		{
			if (minpos[y] != minn)
			{
				b[++cnt] = {1, -1, i, y, minpos[y]};
				b[++cnt] = {1, 1, i, y, minn};
				minpos[y] = minn;
			}
			if (maxpos[y] != maxn)
			{
				b[++cnt] = {2, -1, i, y, maxpos[y]};
				b[++cnt] = {2, 1, i, y, maxn};
				maxpos[y] = maxn;
			}
		}
		else
		{
			b[++cnt] = {1, 1, i, y, minn};
			b[++cnt] = {2, 1, i, y, maxn};
			minpos[y] = maxpos[y] = minn;
		}
		a[x] = y;
	}
	for (int i = 1; i <= cnt; i++)
		c[i] = b[i];
	solve(1, cnt);
	for (int i = 1; i <= q; i++)
		ans[i] += ans[i - 1];
	for (int i = 0; i <= q; i++)
	{
		write(ans[i]);
		putchar('\n');
	}
	return 0;
}

```
