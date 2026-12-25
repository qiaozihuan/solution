考虑一个区间会产生贡献当且仅当区间中蓝球数量增加到区间长度 $-1$，而区间中蓝球数量达到区间长度的时候停止贡献。

拆区间，将区间拆到线段树上。考虑区间中蓝球数量等于区间长度 $-1$，有一个必要条件是每个区间的蓝球数量都至少是区间长度 $-1$。

不妨对每个原来的区间维护一个 $tag$ 表示这里面蓝球的数量，但只有每出现一个线段树区间内的和达到区间长度 $-1$，或达到区间长度时，才更新挂在它上面的所有区间的 $tag$。这样一来总的时间复杂度只有 $O(n \log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 5e5 + 5;

int n, m, pl[N], pr[N], a[N], tag[N];
long long ans;

struct node
{
	int l, r, sum;
	vector<int> vec;
} tree[N << 2];

void build(int l, int r, int x)
{
	tree[x] = {l, r, 0, vector<int>()};
	if(l == r) return;
	int mid = (l + r) >> 1;
	build(l, mid, x << 1);
	build(mid + 1, r, x << 1 | 1);
	return;
}

int query_sum(int l, int r, int x)
{
	if(l <= tree[x].l && tree[x].r <= r) return tree[x].sum;
	int mid = (tree[x].l + tree[x].r) >> 1, res = 0;
	if(l <= mid) res += query_sum(l, r, x << 1);
	if(mid < r) res += query_sum(l, r, x << 1 | 1);
	return res;
}

inline int getlen(int x)
{
	return tree[x].r - tree[x].l + 1;
}

void update_seg(int l, int r, int k, int x)
{
	if(l <= tree[x].l && tree[x].r <= r)
		return (void) (tree[x].vec.push_back(k));
	int mid = (tree[x].l + tree[x].r) >> 1;
	if(l <= mid) update_seg(l, r, k, x << 1);
	if(mid < r) update_seg(l, r, k, x << 1 | 1);
	return;
}

void update_add(int p, int x)
{
	tree[x].sum++;
	if(tree[x].sum == getlen(x) - 1)
	{
		for(auto p : tree[x].vec)
		{
			tag[p] += tree[x].r - tree[x].l;
			if(tag[p] == (pr[p] - pl[p] + 1) - 1) ans += 1ll * p * p;
		}
	}
	if(tree[x].sum == getlen(x))
	{
		for(auto p : tree[x].vec)
		{
			tag[p]++;
			if(tag[p] == (pr[p] - pl[p] + 1) - 1) ans += 1ll * p * p;
			if(tag[p] == (pr[p] - pl[p] + 1)) ans -= 1ll * p * p;
		}
	}
	if(tree[x].l == tree[x].r) return;
	int mid = (tree[x].l + tree[x].r) >> 1;
	if(p <= mid) update_add(p, x << 1);
	else update_add(p, x << 1 | 1);
	return;
}

void solve()
{
	cin >> n >> m; ans = 0;
	build(0, n - 1, 1);
	for(int i = 1; i <= m; i++)
	{
		cin >> pl[i] >> pr[i], tag[i] = 0;
		ans += 1ll * (pl[i] == pr[i]) * i * i;
		update_seg(pl[i], pr[i], i, 1);
	}
	cout << ans << ' ';
	for(int i = 1; i <= n; i++)
	{
		cin >> a[i];
		a[i] = (a[i] + ans) % n;
		update_add(a[i], 1);
		cout << ans << ' ';
	}
	cout << '\n';
	return;
}

signed main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int t; cin >> t;
	while(t--) solve();
	return 0;
}
```
