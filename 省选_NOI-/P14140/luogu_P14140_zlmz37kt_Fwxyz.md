### 解题思路
看到这道题，很浓的数据结构味，注意到没有修改，只有查询，想到把询问离线下来。然后解读一下题意，题意为：查询区间内有多少个值前面小于它的值小于 $k$ 个。

同时你会发现一个性质：固定左端点，右边的值是否能取是固定的。故考虑枚举左端点，当左端点向右移动时，可能会有某个数变得可取，这是因为它左边第 $k$ 个比它小的数（下称 $L_i$ 为该数的下标）不在当前区间内。那么我们就可以维护 $L_i$。

考虑从小到大把 $a_i$ 放进来，用线段树维护当前放进来的数，然后在线段树上二分求出 $L_i$。注意当前面不足 $k$ 个这个数一定可取，特判掉。

然后就可以统计答案了。具体的，我们预处理出每个 $L_i$ 和它对应的 $i$，再枚举左端点，需要移动左端点时，对于左端点作为 $L$ 的 $j$ 加上 1 的贡献。统计答案需要单点加和区间查，显然可以用树状数组维护。

然后就做完了。

### 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 5;
int n, k, m, L[N], ans[N];
struct node{int l, r, id;}a[N], q[N];
bool cmp (node a, node b)
	{return a.l == b.l ? a.r < b.r : a.l < b.l;}
vector <int> v[N];
struct BIT
{
	int c[N];
	#define lowbit(x) (x & -x)
	void add (int x, int d)
	{
		while (x <= n)
			c[x] += d,
			x += lowbit (x);
	}
	int sum (int x)
	{
		int s = 0;
		while (x)
			s += c[x],
			x -= lowbit (x);
		return s;
	}
}s;
struct Segment_Tree
{
	#define ls(x) (x << 1)
	#define rs(x) (x << 1 | 1) 
	int t[N << 2];
	void pushup (int x)
		{t[x] = t[ls (x)] + t[rs (x)];}
	void update (int x, int l, int r, int p)
	{
		if (l == r)
			return t[x] = 1,
				   void ();
		int mid = l + r >> 1;
		if (p <= mid)
			update (ls (x), l, mid, p);
		else
			update (rs (x), mid + 1, r, p);
		pushup (x);
	}
	int query (int x, int l, int r, int L, int R)
	{
		if (L <= l && r <= R)
			return t[x];
		int mid = l + r >> 1, res = 0;
		if (L <= mid)
			res += query (ls (x), l, mid, L, R);
		if (mid < R)
			res += query (rs (x), mid + 1, r, L, R);
		return res;
	}
	int Find (int x, int l, int r, int kk)
	{
		if (l == r)
			return l;
		int mid = l + r >> 1;
		if (t[ls (x)] >= kk)
			return Find (ls (x), l, mid, kk);
		return Find (rs (x), mid + 1, r, kk - t[ls (x)]);
	}
}t;
signed main ()
{
    ios::sync_with_stdio (0);
    cin >> n >> k >> m;
    for (int i = 1; i <= n; ++ i)
    {
    	cin >> a[i].l;
    	a[i].r = i;
	}
	sort (a + 1, a + n + 1, cmp);
	for (int i = 1; i <= n; ++ i)
	{
		int j = a[i].r;
		t.update (1, 1, n, j);
		int tmp = t.query (1, 1, n, 1, max (1, j - 1));
		if (tmp < k)
		{
			L[j] = 0;
			s.add (j, 1);
			continue;
		}
		int f = t.Find (1, 1, n, tmp - k + 1);
		v[L[j] = f].push_back (j);
	}
	for (int i = 1; i <= m; ++ i)
	{
		cin >> q[i].l >> q[i].r;
		q[i].id = i;
	}
	sort (q + 1, q + m + 1, cmp);
	int j = 1;
	for (int i = 1; i <= n; ++ i)
	{
		while (q[j].l == i)
		{
			ans[q[j].id] = s.sum (q[j].r) - s.sum (q[j].l - 1);
			++ j;
		}
		s.add (i, -1);
		for (int ll = 0; ll < v[i].size (); ++ ll)
			s.add (v[i][ll], 1);
	}
	for (int i = 1; i <= m; ++ i)
		cout << ans[i] << '\n';
	return 0;
}
```
