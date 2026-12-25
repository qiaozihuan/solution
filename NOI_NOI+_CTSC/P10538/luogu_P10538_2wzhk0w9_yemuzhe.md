这里提供一种二分队列做法。

先把所有列车按 $A _ i$ 排好序。如果我们设 $f _ {i, t}$ 为时间 $t$ 到达第 $i$ 个星球的最小代价，时间空间都会爆，无法通过。

发现有效的 $(i, t)$ 总共只有 $O (m)$ 种。如果设 $f _ i$ 为坐完第 $i$ 次列车的最小代价，则有转移 $f _ i = \min \limits _ {Y _ j = X _ i, B _ j \le A _ i} \{f _ j + T _ {X _ i} \cdot w (B _ j, A _ i)\} + C _ i$，其中 $w (l, r)$ 为时间段 $(l, r)$ 包含的吃饭区间数量。

注意到对于 $a \le b \le c \le d$，有 $w (a, c) + w (b, d) \le w (a, d) + w (b, c)$（后者会多出 $l \in (a, b]$，$r \in [c, d)$ 的区间）。于是对于 $X _ i$ 相同的列车，可以做一遍决策单调性（二分队列）。

注意到一个决策 $i$ 被插入第 $Y _ i$ 个队列的时间 $B _ i$ 并不一定升序，于是我们可以把这些决策压进第 $Y _ i$ 个小根堆里，等处理到后面的 $X _ u = Y _ i$ 时再依次弹出时间 $\le A _ u$ 的决策，加入二分队列即可。

（不知道有没有更优的二分队列做法？）

你说不会维护 $w (l, r)$？跑一遍主席树即可。

警钟撅烂：注意二分队列不要写错！！！

```cpp
#include <cstdio>
#include <algorithm>
#include <vector>
#include <queue>
#define N 100005
#define T 400005
#define NLGT 2000005
#define find(x) (lower_bound(lsh+1,lsh+tot+1,x)-lsh)
#define val(id,x,u,v) (f[id]+(long long)::w[x]*((u)<tot?ask(root[(v)-1],1,tot,(u)+1):0))
using namespace std;

const long long inf = 1e18;

int n, m, k, w[N], l[N], r[N], cnt[N];
int tot, lsh[T], lt[N], rt[N];
long long f[N];

struct train
{
	int x, y, a, b, c;
	bool operator < (train a) {return this -> a < a.a;}
} a[N];

struct node
{
	int l, r, x, id;
	node () {}
	node (int u, int v, int w, int t) {l = u, r = v, x = w, id = t;}
	friend bool operator < (node a, node b) {return a.x > b.x;}
};

vector <int> dish[T];
vector <node> q[N];
priority_queue <node> Q[N];

namespace segment_tree
{
	int to, root[T];
	
	struct st
	{
		int lc, rc, sum;
		#define lc(p) tr[p].lc
		#define rc(p) tr[p].rc
		#define sum(p) tr[p].sum
	} tr[NLGT];
	
	void add (int &p, int q, int l, int r, int x)
	{
		tr[p = ++ to] = tr[q], sum (p) ++;
		if (l == r) return ;
		int mid = l + r >> 1;
		if (x <= mid) add (lc (p), lc (q), l, mid, x);
		else add (rc (p), rc (q), mid + 1, r, x);
		return ;
	}
	
	int ask (int p, int l, int r, int x)
	{
		if (!p) return 0;
		if (l == r) return sum (p);
		int mid = l + r >> 1;
		if (x <= mid) return ask (lc (p), l, mid, x) + sum (rc (p));
		return ask (rc (p), mid + 1, r, x);
	}
}
using namespace segment_tree;

int search (int x, int y, int u, int id)
{
	int l = q[x][y].l, r = q[x][y].r;
	while (l < r)
	{
		int mid = l + r + 1 >> 1;
		if (val (q[x][y].id, x, q[x][y].x, mid) < val (id, x, u, mid)) l = mid;
		else r = mid - 1;
	}
	return l;
}

void join (int x, int id, int u)
{
	while (lt[x] <= rt[x] && val (id, x, u, q[x][rt[x]].l) <= val (q[x][rt[x]].id, x, q[x][rt[x]].x, q[x][rt[x]].l)) rt[x] --;
	if (lt[x] <= rt[x]) q[x][rt[x]].r = search (x, rt[x], u, id);
	int pos = lt[x] <= rt[x] ? q[x][rt[x]].r : u;
	if (pos < tot) q[x][++ rt[x]] = node (pos + 1, tot, u, id);
	return ;
}

long long solve (int n, int m, int k, vector <int> W, vector <int> X, vector <int> Y, vector <int> A, vector <int> B, vector <int> C, vector <int> L, vector <int> R)
{
	long long ans = inf;
	::n = n, ::m = m, ::k = k, cnt[1] ++, lsh[++ tot] = 0;
	for (int i = 1; i <= n; i ++) w[i] = W[i - 1];
	for (int i = 1; i <= m; i ++)
	{
		a[i].x = X[i - 1] + 1, a[i].y = Y[i - 1] + 1, a[i].c = C[i - 1];
		lsh[++ tot] = a[i].a = A[i - 1], lsh[++ tot] = a[i].b = B[i - 1];
	}
	for (int i = 1; i <= k; i ++)
	{
		lsh[++ tot] = l[i] = L[i - 1], lsh[++ tot] = r[i] = R[i - 1];
	}
	sort (lsh + 1, lsh + tot + 1);
	tot = unique (lsh + 1, lsh + tot + 1) - lsh - 1;
	for (int i = 1; i <= m; i ++)
	{
		a[i].a = find (a[i].a), a[i].b = find (a[i].b), cnt[a[i].y] ++;
	}
	for (int i = 1; i <= n; i ++)
	{
		q[i] = vector <node> (cnt[i] + 2, node ()), lt[i] = 1, rt[i] = 0;
	}
	for (int i = 1; i <= k; i ++)
	{
		l[i] = find (l[i]), r[i] = find (r[i]);
		dish[r[i]].emplace_back (l[i]);
	}
	for (int i = 1; i <= tot; i ++)
	{
		root[i] = root[i - 1];
		for (auto j : dish[i]) add (root[i], root[i], 1, tot, j);
	}
	sort (a + 1, a + m + 1), q[1][++ rt[1]] = node (1, tot, 1, 0);
	for (int i = 1; i <= m; i ++)
	{
		int x = a[i].x, y = a[i].y, u = a[i].a, v = a[i].b, w = a[i].c;
		while (lt[x] <= rt[x] && q[x][lt[x]].r < u) lt[x] ++;
		while (!Q[x].empty () && Q[x].top ().x <= u)
		{
			if (lt[x] <= rt[x]) q[x][lt[x]].l = u;
			join (x, Q[x].top ().id, Q[x].top ().x), Q[x].pop ();
		}
		if (lt[x] > rt[x]) continue;
		f[i] = val (q[x][lt[x]].id, x, q[x][lt[x]].x, u) + w;
		if (y == n) ans = min (ans, val (i, y, v, tot + 1));
		Q[y].push (node (0, 0, v, i));
	}
	return ans < inf ? ans : -1;
}
```
