我们需要知道的信息只有每个时刻所有 $\ge X$ 的点中 $x, y$ 坐标的最小、最大值。不妨先只考虑其中一个，例如每个时刻 $i$ 的关键点中 $x$ 的最小值。

记上面的这个东西为 $x_i$，那么显然 $x_i$ 单调不降。我们可以只维护 $x = x_i$ 这一条线上的信息，一旦当前的 $x_i$ 不合法（合法当且仅当这条线上的全局最大值 $\ge X$），就把它向右移动，直到合法为止。

这样总时间复杂度是 $O(n \log n)$ 的，做四次就可以了。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define int long long
const int N = 4e5 + 5;

int u[N], d[N], l[N], r[N], c[N], totx, toty, xb[N], yb[N];
int xu[N], xd[N], yl[N], yr[N], h, w, n, X;
vector<int> vxu[N], vyl[N], vxd[N], vyr[N];

struct node
{
	int l, r, maxi, tag;
} tree[N << 2];

void pushup(int x)
{
	tree[x].maxi = max(tree[x << 1].maxi, tree[x << 1 | 1].maxi);
}

void maketag(int x, int k)
{
	tree[x].maxi += k;
	tree[x].tag += k;
	return;
}

void pushdown(int x)
{
	if(!tree[x].tag) return;
	maketag(x << 1, tree[x].tag);
	maketag(x << 1 | 1, tree[x].tag);
	tree[x].tag = 0;
	return;
}

void build(int l, int r, int x)
{
	tree[x] = {l, r, 0, 0};
	if(l == r) return;
	int mid = (l + r) >> 1;
	build(l, mid, x << 1);
	build(mid + 1, r, x << 1 | 1);
	return;
}

void update(int l, int r, int k, int x)
{
	if(l <= tree[x].l && tree[x].r <= r)
		return (void) (maketag(x, k));
	int mid = (tree[x].l + tree[x].r) >> 1;
	pushdown(x);
	if(l <= mid) update(l, r, k, x << 1);
	if(mid < r) update(l, r, k, x << 1 | 1);
	pushup(x);
	return;
}

int query(int l, int r, int x)
{
	if(l <= tree[x].l && tree[x].r <= r) return tree[x].maxi;
	int mid = (tree[x].l + tree[x].r) >> 1, res = 0;
	pushdown(x);
	if(l <= mid) res += query(l, r, x << 1);
	if(mid < r) res += query(l, r, x << 1 | 1);
	return res;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> h >> w >> n >> X;
	for(int i = 1; i <= n; i++)
	{
		cin >> u[i] >> d[i] >> l[i] >> r[i] >> c[i];
		xb[++totx] = u[i], xb[++totx] = d[i];
		yb[++toty] = l[i], yb[++toty] = r[i];
	}
	sort(xb + 1, xb + totx + 1);
	sort(yb + 1, yb + toty + 1);
	totx = unique(xb + 1, xb + totx + 1) - xb - 1;
	toty = unique(yb + 1, yb + toty + 1) - yb - 1;
	for(int i = 1; i <= n; i++)
	{
		u[i] = lower_bound(xb + 1, xb + totx + 1, u[i]) - xb;
		d[i] = lower_bound(xb + 1, xb + totx + 1, d[i]) - xb;
		l[i] = lower_bound(yb + 1, yb + toty + 1, l[i]) - yb;
		r[i] = lower_bound(yb + 1, yb + toty + 1, r[i]) - yb;
		vxu[u[i]].push_back(i), vxd[d[i]].push_back(i);
		vyl[l[i]].push_back(i), vyr[r[i]].push_back(i);
	}
	build(1, toty, 1);
	for(int i = 1; i <= totx; i++)
	{
		for(auto p : vxu[i]) update(l[p], r[p], c[p], 1);
		if(!xu[n] && tree[1].maxi >= X) xu[n] = i;
		if(tree[1].maxi >= X) xd[n] = i;
		for(auto p : vxd[i]) update(l[p], r[p], -c[p], 1);
	}
	build(1, totx, 1);
	for(int i = 1; i <= toty; i++)
	{
		for(auto p : vyl[i]) update(u[p], d[p], c[p], 1);
		if(!yl[n] && tree[1].maxi >= X) yl[n] = i;
		if(tree[1].maxi >= X) yr[n] = i;
		for(auto p : vyr[i]) update(u[p], d[p], -c[p], 1);
	}
	
	build(1, toty, 1);
	for(int i = 1; i <= xu[n]; i++)
	{
		for(auto p : vxd[i - 1]) update(l[p], r[p], -c[p], 1);
		for(auto p : vxu[i]) update(l[p], r[p], c[p], 1);
	}
	for(int i = n - 1; i >= 1; i--)
	{
		xu[i] = xu[i + 1];
		if(u[i + 1] <= xu[i] && xu[i] <= d[i + 1])
			update(l[i + 1], r[i + 1], -c[i + 1], 1);
		while(tree[1].maxi < X && xu[i] <= totx)
		{
			xu[i]++;
			for(auto p : vxd[xu[i] - 1])
				if(p <= i) update(l[p], r[p], -c[p], 1);
			for(auto p : vxu[xu[i]])
				if(p <= i) update(l[p], r[p], c[p], 1);
		}
	}
	
	build(1, toty, 1);
	for(int i = 1; i <= xd[n]; i++)
	{
		for(auto p : vxd[i - 1]) update(l[p], r[p], -c[p], 1);
		for(auto p : vxu[i]) update(l[p], r[p], c[p], 1);
	}
	for(int i = n - 1; i >= 1; i--)
	{
		xd[i] = xd[i + 1];
		if(u[i + 1] <= xd[i] && xd[i] <= d[i + 1])
			update(l[i + 1], r[i + 1], -c[i + 1], 1);
		while(tree[1].maxi < X && xd[i] >= 1)
		{
			
			for(auto p : vxu[xd[i]])
				if(p <= i) update(l[p], r[p], -c[p], 1);
			for(auto p : vxd[xd[i] - 1])
				if(p <= i) update(l[p], r[p], c[p], 1);
			xd[i]--;
		}
	}
	
	build(1, totx, 1);
	for(int i = 1; i <= yl[n]; i++)
	{
		for(auto p : vyr[i - 1]) update(u[p], d[p], -c[p], 1);
		for(auto p : vyl[i]) update(u[p], d[p], c[p], 1);
	}
	for(int i = n - 1; i >= 1; i--)
	{
		yl[i] = yl[i + 1];
		if(l[i + 1] <= yl[i] && yl[i] <= r[i + 1])
			update(u[i + 1], d[i + 1], -c[i + 1], 1);
		while(tree[1].maxi < X && yl[i] <= toty)
		{
			yl[i]++;
			for(auto p : vyr[yl[i] - 1])
				if(p <= i) update(u[p], d[p], -c[p], 1);
			for(auto p : vyl[yl[i]])
				if(p <= i) update(u[p], d[p], c[p], 1);
		}
	}
	
	build(1, totx, 1);
	for(int i = 1; i <= yr[n]; i++)
	{
		for(auto p : vyr[i - 1]) update(u[p], d[p], -c[p], 1);
		for(auto p : vyl[i]) update(u[p], d[p], c[p], 1);
	}
	for(int i = n - 1; i >= 1; i--)
	{
		yr[i] = yr[i + 1];
		if(l[i + 1] <= yr[i] && yr[i] <= r[i + 1])
			update(u[i + 1], d[i + 1], -c[i + 1], 1);
		while(tree[1].maxi < X && yr[i] >= 1)
		{
			for(auto p : vyl[yr[i]])
				if(p <= i) update(u[p], d[p], -c[p], 1);
			for(auto p : vyr[yr[i] - 1])
				if(p <= i) update(u[p], d[p], c[p], 1);
			yr[i]--;
		}
	}

	for(int i = 1; i <= n; i++)
	{
		if(xu[i] > totx || xu[i] == 0 || xd[i] > totx || xd[i] == 0 || yl[i] > toty || yl[i] == 0 || yr[i] > toty || yr[i] == 0) cout << 0 << '\n';
		else cout << (xb[xd[i]] - xb[xu[i]] + 1) * (yb[yr[i]] - yb[yl[i]] + 1) << '\n';
	}
	return 0;
}
```
