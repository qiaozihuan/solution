### 解题思路
考虑分块，对于每个块的所有值维护一个堆。这样子整块就可以直接把最大值拿出来，然后把修改值和最大值交换。但是对于散块的情况，我们需要重构，上面的信息显然不够。

下面是一个有用的发现：操作的顺序不会影响。那么我们可以用一个小根堆来维护对于一个整块的操作，那么就可以在原数组的基础上每次遇到比堆顶大的就改为堆顶，然后弹掉堆顶，加入当前元素。那么散块的情况就处理完了。

### 具体实现
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 4e5 + 5, B = 500;
int T = 1, n, q, a[N], l, r, x, bl[N], L[N], R[N];
priority_queue <int> t[N];
priority_queue <int, vector <int>, greater <int> > p[N];
void rebuild (int x)
{
	for (int i = L[x]; i <= R[x]; ++ i)
		p[x].push (a[i]),
		a[i] = p[x].top (),
		p[x].pop ();
	while (p[x].size ())
		p[x].pop ();
}
int query (int l, int r, int x)
{
	int lx = bl[l], rx = bl[r];
	if (lx == rx)
	{
		rebuild (lx);
		for (int i = l; i <= r; ++ i)
			if (x < a[i])
				swap (a[i], x);
		while (t[lx].size ())
			t[lx].pop ();
		for (int i = L[lx]; i <= R[lx]; ++ i)
			t[lx].push (a[i]);
		return x;
	}
	rebuild (lx);
	rebuild (rx);
	for (int i = l; i <= R[lx]; ++ i)
		if (x < a[i])
			swap (a[i], x);
	while (t[lx].size ())
		t[lx].pop ();
	for (int i = L[lx]; i <= R[lx]; ++ i)
		t[lx].push (a[i]);
	for (int i = lx + 1; i < rx; ++ i)
	{
		p[i].push (x);
		t[i].push (x);
		x = t[i].top ();
		t[i].pop ();
	}
	for (int i = L[rx]; i <= r; ++ i)
		if (x < a[i])
			swap (a[i], x);
	while (t[rx].size ())
		t[rx].pop ();
	for (int i = L[rx]; i <= R[rx]; ++ i)
		t[rx].push (a[i]);
	return x;
}
void solve ()
{
	cin >> n >> q;
	for (int i = 1; i <= n; ++ i)
		cin >> a[i];
	int b = 0;
	for (int i = 1; i <= n; i += B)
	{
		++ b;
		for (int j = 0; j < B && i + j <= n; ++ j)
			t[b].push (a[i + j]),
			bl[i + j] = (i - 1) / B + 1;
		L[b] = i;
		R[b] = min (n, i + B - 1);
	}
	while (q --)
	{
		cin >> l >> r >> x;
		if (l <= r)
			cout << query (l, r, x) << '\n';
		else
			cout << query (1, r, query (l, n, x)) << '\n';
	}
}
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0);
	while (T --)
		solve ();
	return 0;
}
```
