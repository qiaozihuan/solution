根据题目意思，对于位置 $i$ 能否被选择，取决于在区间 $[l, i]$ 中比 $a[i]$ 小的数的个数。

我们用 $g[i]$ 表示在整个数组中在 $i$ 左边比 $a[i]$ 小的数的数量，用 $ll[i]$ 表示位置 $i$ 能够成为攻击目标的最小左边界，二者都用树状数组来预处理。

对于每一个查询，我们先用左端点大小排序，之后用扫描线来维护左边界，并用树状数组处理。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 4e6 + 10;
int n, k, q;
int a[N], pos[N], g[N], ll[N], ans[N];
struct les
{
	int c[N];
	void upd(int x, int v)
	{
		for(; x <= n; x += (x & -x)) c[x] += v;
	}
	int qry(int x)
	{
		int res = 0;
		for(; x; x -= (x & -x)) res += c[x];
		return res;
	}
}t1, t2, t3;
vector <int> op[N];
struct node
{
	int l, r, id;
}idx[N];
bool cmp(node x, node y)
{
	return x.l < y.l;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
    cout.tie(0);
	cin >> n >> k >> q;
	for(int i = 1; i <= n; i++) cin >> a[i], pos[a[i]] = i;
	for(int i = 1; i <= n; i++)
	{
		g[i] = t1.qry(a[i] - 1);
		t1.upd(a[i], 1);
	}
	for(int i = 1; i <= n; i++)
	{
		int j = pos[i];
		if(g[j] < k) ll[j] = 1;
		else
		{
			int l = 1, r = n, num = g[j] - k + 1;
			while(l <= r)
			{
				int mid = (l + r) >> 1;
				if(t2.qry(mid) >= num) r = mid - 1;
				else l = mid + 1;
			}
			ll[j] = l + 1;
		}
		t2.upd(j, 1);
	}
	for(int i = 1; i <= n; i++) if(ll[i] <= n) op[ll[i]].push_back(i);
	for(int i = 1; i <= n; i++)
	{
		cin >> idx[i].l >> idx[i].r;
		idx[i].id = i;
	}
	sort(idx + 1, idx + 1 + q, cmp);
	int now = 1;
	for(int i = 1; i <= q; i++)
	{
		int l = idx[i].l, r = idx[i].r;
		while(now <= l)
		{
			for(auto x : op[now]) t3.upd(x, 1);
			now++;
		}
		ans[idx[i].id] = t3.qry(r) - t3.qry(l - 1);
	}
	for(int i = 1; i <= q; i++) cout << ans[i] << "\n";
}
```
