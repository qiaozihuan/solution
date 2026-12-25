写了 7KB，写篇题解纪念一下。

如果没有操作 5，那就是树剖线段树模板题。而操作 5 就是树上的文艺平衡树。所以，我们先对树做一个重链剖分，然后用平衡树维护这五个操作即可。

重点说一下操作 5：

![](https://cdn.luogu.com.cn/upload/image_hosting/63nrcian.png)

当我们翻转从 $3$ 到 $7$ 的路径时，我们通过树剖将这条路径分成了 $3 \rightarrow 2$，$1 \rightarrow 6$ 和 $7$ 三个部分。我们将这三条链从平衡树中分裂出来，然后将它们反转，最后再把合并到原来的平衡树上。

那具体怎么实现呢？我用的是 FHQ-Treap。先把每条重链的 dfs 序区间存下来。然后倒着依次把每个区间 split 出来，合并到一个新的平衡树里面，给这棵平衡树的根打一个反转标记。最后再把这棵平衡树插到原来的平衡树里面即可。

给个操作 5 的代码：

```cpp
pii interval[N];
void Reverse(int x, int y)
{
	int cur = 0;
	while (top[x] != top[y])
	{
		if (dep[top[x]] < dep[top[y]]) swap(x, y);
		interval[++cur] = md(dfn[top[x]], dfn[x]); // 把每条链存下来
		x = fa[top[x]];
	}
	if (dep[x] > dep[y]) swap(x, y);
	interval[++cur] = md(dfn[x], dfn[y]); // 把每条链存下来
	int nowroot = 0, del = 0;
	for (int i = cur; i >= 1; i--)
	{
		int l = interval[i].ft, r = interval[i].sd;
		int L, M, R;
		split(root, r - del, M, R);
		split(M, l - del - 1, L, M); // 把每个区间 split 出来
		del += tr[M].siz; // 记录裂出来多少个数
		nowroot = merge(nowroot, M); // 合并到新的平衡树里
		root = merge(L, R);
	}
	tr[nowroot].rev ^= 1; // 打 reverse 标记
	for (int i = cur; i >= 1; i--)
	{
		int l = interval[i].ft, r = interval[i].sd;
		int L, M, R;
		split(root, l - 1, L, R);
		split(nowroot, r - l + 1, M, nowroot);
		root = merge(merge(L, M), R); // 合并到原来的平衡树里
	}
}
```

**注意**：路径上的点权和是 $\mathcal{O}(n^2w)$ 级别的，要开 long long。

代码有点长。

::::info[完整代码]

```cpp
#include <bits/stdc++.h>
#define ft first
#define sd second
#define endl '\n'
#define pb push_back
#define md make_pair
#define gc() getchar()
#define pc(ch) putchar(ch)
#define umap unordered_map
#define pque priority_queue
using namespace std;
typedef double db;
typedef long long ll;
typedef unsigned long long ull;
typedef __int128 bint;
typedef pair<int, int> pii;
typedef pair<pii, int> pi1;
typedef pair<pii, pii> pi2;
const ll INF = 0x3f3f3f3f;
const db Pi = acos(-1.0);
inline ll read()
{
	ll res = 0, f = 1; char ch = gc();
	while (ch < '0' || ch > '9') f = (ch == '-' ? -1 : f), ch = gc();
	while (ch >= '0' && ch <= '9') res = (res << 1) + (res << 3) + (ch ^ 48), ch = gc();
	return res * f;
}
inline void write(ll x)
{
	if (x < 0) x = -x, pc('-');
	if (x > 9) write(x / 10);
	pc(x % 10 + '0');
}
inline void writech(ll x, char ch) { write(x), pc(ch); }
const int N = 5e4 + 5;
int n, m, r;
struct Treap {
	int ls, rs, siz, val, key;
	int minw, maxw; ll sum;
	int rev, lazy;
} tr[N];
int root, cnt;
mt19937 Rand(time(0));
void Add(int x)
{
	cnt++;
	tr[cnt].siz = 1, tr[cnt].val = x, tr[cnt].key = Rand();
	tr[cnt].minw = tr[cnt].maxw = tr[cnt].sum = x;
	tr[cnt].rev = tr[cnt].lazy = tr[cnt].ls = tr[cnt].rs = 0;
}
void update(int u)
{
	tr[u].siz = 1;
	tr[u].minw = tr[u].maxw = tr[u].sum = tr[u].val;
	if (tr[u].ls)
	{
		tr[u].siz += tr[tr[u].ls].siz;
		tr[u].minw = min(tr[u].minw, tr[tr[u].ls].minw);
		tr[u].maxw = max(tr[u].maxw, tr[tr[u].ls].maxw);
		tr[u].sum += tr[tr[u].ls].sum;
	}
	if (tr[u].rs)
	{
		tr[u].siz += tr[tr[u].rs].siz;
		tr[u].minw = min(tr[u].minw, tr[tr[u].rs].minw);
		tr[u].maxw = max(tr[u].maxw, tr[tr[u].rs].maxw);
		tr[u].sum += tr[tr[u].rs].sum;
	}
}
void pushdown(int u)
{
	if (tr[u].rev)
	{
		swap(tr[u].ls, tr[u].rs);
		tr[tr[u].ls].rev ^= 1, tr[tr[u].rs].rev ^= 1;
		tr[u].rev = 0;
	}
	if (tr[u].lazy)
	{
		tr[tr[u].ls].sum += tr[u].lazy * tr[tr[u].ls].siz, tr[tr[u].rs].sum += tr[u].lazy * tr[tr[u].rs].siz;
		tr[tr[u].ls].minw += tr[u].lazy, tr[tr[u].rs].minw += tr[u].lazy;
		tr[tr[u].ls].maxw += tr[u].lazy, tr[tr[u].rs].maxw += tr[u].lazy;
		tr[tr[u].ls].val += tr[u].lazy, tr[tr[u].rs].val += tr[u].lazy;
		tr[tr[u].ls].lazy += tr[u].lazy, tr[tr[u].rs].lazy += tr[u].lazy;
		tr[u].lazy = 0;
	}
}
void split(int u, int x, int &l, int &r)
{
	if (!u) return l = r = 0, void();
	pushdown(u);
	if (tr[tr[u].ls].siz + 1 <= x) l = u, split(tr[u].rs, x - tr[tr[u].ls].siz - 1, tr[u].rs, r);
	else r = u, split(tr[u].ls, x, l, tr[u].ls);
	update(u);
}
int merge(int l, int r)
{
	if (!l) return r;
	if (!r) return l;
	pushdown(l); pushdown(r);
	if (tr[l].key < tr[r].key)
	{
		tr[l].rs = merge(tr[l].rs, r);
		update(l);
		return l;
	}
	else
	{
		tr[r].ls = merge(l, tr[r].ls);
		update(r);
		return r;
	}
}
int kth(int u, int k)
{
	pushdown(u);
	if (k <= tr[tr[u].ls].siz) return kth(tr[u].ls, k);
	else if (k == tr[tr[u].ls].siz + 1) return u;
	else
	{
		k -= (tr[tr[u].ls].siz + 1);
		return kth(tr[u].rs, k);
	}
}
void out(int u)
{
	if (!u) return ;
	out(tr[u].ls);
	cout << tr[u].val << " ";
	out(tr[u].rs);
}
void outln(int u)
{
	out(u);
	cout << endl;
}
vector<int> e[N];
int siz[N], son[N], fa[N];
int dep[N];
void dfs1(int u, int f)
{
	siz[u] = 1, fa[u] = f;
	dep[u] = dep[f] + 1;
	for (int v : e[u])
	{
		if (v == f) continue;
		dfs1(v, u);
		siz[u] += siz[v];
		if (siz[v] > siz[son[u]]) son[u] = v;
	}
}
int top[N];
int dfn[N], dfc, rev[N];
void dfs2(int u, int tp)
{
	top[u] = tp;
	rev[dfn[u] = ++dfc] = u;
	if (son[u]) dfs2(son[u], tp);
	for (int v : e[u])
	{
		if (v == son[u] || v == fa[u]) continue;
		dfs2(v, v);
	}
}
void update_interval(int l, int r, int w)
{
	int L, M, R;
	split(root, r, M, R);
	split(M, l - 1, L, M);
	tr[M].lazy += w;
	tr[M].val += w, tr[M].minw += w, tr[M].maxw += w, tr[M].sum += w * tr[M].siz;
	root = merge(merge(L, M), R);
}
void update_path(int x, int y, int w)
{
	while (top[x] != top[y])
	{
		if (dep[top[x]] < dep[top[y]]) swap(x, y);
		update_interval(dfn[top[x]], dfn[x], w);
		x = fa[top[x]];
	}
	if (dep[x] > dep[y]) swap(x, y);
	update_interval(dfn[x], dfn[y], w);
}
ll query_sum(int l, int r)
{
	int L, M, R;
	split(root, r, M, R);
	split(M, l - 1, L, M);
	ll res = tr[M].sum;
	root = merge(merge(L, M), R);
	return res;
}
ll Query_sum(int x, int y)
{
	ll res = 0;
	while (top[x] != top[y])
	{
		if (dep[top[x]] < dep[top[y]]) swap(x, y);
		res += query_sum(dfn[top[x]], dfn[x]);
		x = fa[top[x]];
	}
	if (dep[x] > dep[y]) swap(x, y);
	res += query_sum(dfn[x], dfn[y]);
	return res;
}
int query_min(int l, int r)
{
	int L, M, R;
	split(root, r, M, R);
	split(M, l - 1, L, M);
	int res = tr[M].minw;
	root = merge(merge(L, M), R);
	return res;
}
int Query_min(int x, int y)
{
	int res = INF;
	while (top[x] != top[y])
	{
		if (dep[top[x]] < dep[top[y]]) swap(x, y);
		res = min(res, query_min(dfn[top[x]], dfn[x]));
		x = fa[top[x]];
	}
	if (dep[x] > dep[y]) swap(x, y);
	res = min(res, query_min(dfn[x], dfn[y]));
	return res;
}
int query_max(int l, int r)
{
	int L, M, R;
	split(root, r, M, R);
	split(M, l - 1, L, M);
	int res = tr[M].maxw;
	root = merge(merge(L, M), R);
	return res;
}
int Query_max(int x, int y)
{
	int res = 0;
	while (top[x] != top[y])
	{
		if (dep[top[x]] < dep[top[y]]) swap(x, y);
		res = max(res, query_max(dfn[top[x]], dfn[x]));
		x = fa[top[x]];
	}
	if (dep[x] > dep[y]) swap(x, y);
	res = max(res, query_max(dfn[x], dfn[y]));
	return res;
}
void reverse_interval(int l, int r)
{
	int L, M, R;
	split(root, r, M, R);
	split(M, l - 1, L, M);
	tr[M].rev ^= 1;
	root = merge(merge(L, M), R);
}
pii interval[N];
void Reverse(int x, int y)
{
	int cur = 0;
	while (top[x] != top[y])
	{
		if (dep[top[x]] < dep[top[y]]) swap(x, y);
		interval[++cur] = md(dfn[top[x]], dfn[x]);
		x = fa[top[x]];
	}
	if (dep[x] > dep[y]) swap(x, y);
	interval[++cur] = md(dfn[x], dfn[y]);
	int nowroot = 0, del = 0;
	for (int i = cur; i >= 1; i--)
	{
		int l = interval[i].ft, r = interval[i].sd;
		int L, M, R;
		split(root, r - del, M, R);
		split(M, l - del - 1, L, M);
		del += tr[M].siz;
		nowroot = merge(nowroot, M);
		root = merge(L, R);
	}
	tr[nowroot].rev ^= 1;
	for (int i = cur; i >= 1; i--)
	{
		int l = interval[i].ft, r = interval[i].sd;
		int L, M, R;
		split(root, l - 1, L, R);
		split(nowroot, r - l + 1, M, nowroot);
		root = merge(merge(L, M), R);
	}
}
signed main()
{
	n = read(), m = read(), r = read();
	for (int i = 1; i < n; i++)
	{
		int u = read(), v = read();
		e[u].pb(v); e[v].pb(u);
	}
	dfs1(r, 0);
	dfs2(r, r);
	for (int i = 1; i <= n; i++)
	{
		Add(0);
		root = merge(root, cnt);
	}
	while (m--)
	{
		string opt; cin >> opt;
		if (opt == "Increase")
		{
			int x = read(), y = read(), w = read();
			update_path(x, y, w);
		}
		if (opt == "Sum")
		{
			int x = read(), y = read();
			writech(Query_sum(x, y), '\n');
		}
		if (opt == "Major")
		{
			int x = read(), y = read();
			writech(Query_max(x, y), '\n');
		}
		if (opt == "Minor")
		{
			int x = read(), y = read();
			writech(Query_min(x, y), '\n');
		}
		if (opt == "Invert")
		{
			int x = read(), y = read();
			Reverse(x, y);
		}
	}
	return 0;
}

```

::::
