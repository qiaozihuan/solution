我们发现一个符合要求的图形是一个环，所以考虑用并查集。

好，那现在怎么处理点修改呢？其实很简单，我们想个事，如果一个点的状态被改变，肯定会有一些边被断开或者连上。这是就能发现好像和线段树分治的模板题很像，一个点如果出现，就连上与他同一行或同一列的点，反之亦然，而且一个点的出现或者消失是有时间段的（当然也可能出现到最后还在的情况）。

所以我们还是用线段树对时间进行分治，用并查集维护环就好了。

当然，因为 $ n $ 有亿点点大，所以读入的时候还需要离散化一下捏~

code：
```cpp
# include <bits/stdc++.h>
# define endl '\n'
using namespace std;
const int N = 2e6 + 5;
int fa[N], siz[N], n;
stack <int> q;
using size_s = unsigned int;
struct que
{
	int u, v, l, r;
}a[N];
int find (int x)
{
	return x == fa[x] ? x : find (fa[x]);
}
bool merge (int x, int y)
{
	x = find (x), y = find (y);
	if (x == y) return 0;
	if (siz[x] < siz[y])
	{
		swap (x, y);
	}
	fa[y] = x;
	siz[x] += siz[y];
	q.push (y);
	return 1;
}
void cut ()
{
	int x = q.top();
	q.pop();
	int y = fa[x];
	fa[x] = x;
	siz[y] -= siz[x];
}
struct node
{
	int x, y;
	node (int x, int y) :
		x (x), y (y) {}
	bool operator < (const node &b) const
	{
		return x == b.x ? y < b.y : x < b.x;
	}
};
struct SegTree
{
	size_s l, r, mid;
	SegTree *ls, *rs;
	vector <node> stk;
	SegTree () {}
	SegTree (size_s s, size_s t) :
	l {s}, r {t}, mid { (l + r) >> 1 },
	ls {nullptr}, rs {nullptr}
	{
		if (l == r)
		{
			return;
		}
		ls = new SegTree (l, mid + 0);
		rs = new SegTree (mid + 1, r);
	}
	void modify (size_s s, size_s t, node x)
	{
		if (s > t) return;//如果一个点同时出现以及被删，就忽略这次操作。
//		cout << l << ' ' << r << endl;
		if (s <= l and r <= t)
		{
			stk.push_back (x);
			return;
		}
		if (mid >= s) ls -> modify (s, t, x);
		if (mid <  t) rs -> modify (s, t, x);
	}
	void solve (bool check)
	{
//		cout << l << ' ' << r << endl;
		int cnt = 0;
		for (auto now : stk)
		{
			int u = now.x;
			int v = now.y;
			if (find (u) == find (v))
			{
				check = 0;
				for (int i = l; i <= r; i ++)
				{
					cout << "Yes" << endl;
				}
				goto home;
			}
			else
			{
				if (merge (u, v)) cnt ++;
			}
		}
		if (l == r)
		{
			cout << (check ? "No" : "Yes") << endl;
		}
		else
		{
			ls -> solve (true);
			rs -> solve (true);
		}
		home : ;
		while (cnt --)
		{
			cut ();
		}
	}
};//线段树分治模板。
map <node, int> mp;
int m, t;
int main ()
{
	ios :: sync_with_stdio (0);
	cin.tie (0), cout.tie (0);
	cin >> n >> m;
	for (int i = 1; i <= m; i ++)
	{
		int x, y;
		cin >> x >> y;
		y += n;
		mp[node (x, y)] = 1;
	}
	cin >> t;
	SegTree tr = SegTree (1, t);
	for (int i = 1; i <= n * 2; i ++) fa[i] = i, siz[i] = 1;
	for (int i = 1; i <= t; i ++)
	{
		int x, y;
		cin >> x >> y;
		y += n;
		if (mp[node (x, y)])
		{
			tr.modify (mp[node (x, y)], i - 1, node (x, y));//因为要和与他同一行以及同一列的连边，所以给每行每列一个超级源点，每次就连源点就好了，免得暴力连边坠机。
			mp.erase (node (x, y));
		}
		else
		{
			mp[node (x, y)] = i;
		}
	}
	for (auto it : mp)
	{
		tr.modify (it.second, t, it.first);//把最后还没加的点加进去。
	}
	tr.solve (true);//求答案。
}
```
