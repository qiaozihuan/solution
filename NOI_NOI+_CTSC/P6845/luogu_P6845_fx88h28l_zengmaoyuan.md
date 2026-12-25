~~为什么题解里没有动态边分治做法~~
## 题目大意
[题目链接](https://www.luogu.com.cn/problem/P6845)  

有一棵边带权的树，含 $n$ 个节点。

有 $q$ 次修改，每次修改一条边的边权，求修改完成后树的直径。

$n,q \le 10^5$，$w \le 2 \times 10^{13}$, **强制在线**

## Solution

前置知识：边分治、线段树（~~不会有人学了树分治还不会线段树吧~~）

类似于[P2056 [ZJOI2007] 捉迷藏](https://www.luogu.com.cn/problem/P2056)，我们可以通过一个堆来维护总体答案。但是用点分治在更新时考虑一条边是否会被点分树祖先经过比较困难。于是我们考虑边分治。

### build

先三度化。在构建边分树时，对于一条重边（这条边的两个点代表的子树大小最相近）的两个点（为了方便，我们叫它们 $L$ （左节点）和 $R$ （右节点），其代表子树为左子树和右子树），我们需要分别求出它们子树内的节点到它们的距离，则经过当前边的最大路径长度为 $左子树中距离最大值+当前边权+右子树中距离最大值$ ，将其加入总堆。图：

但是我们发现我们需要修改，即左右子树距离最大值可能会变，我们需要动态维护它。于是我们可以分别将左右子树中每一个节点按照dfn序将其到左/右节点的距离拍到线段树上。注意这里的dfn序指的是相对dfn序，因为每个点可能属于不同边分治块里，其子树不同。

### update

对于一条边的修改，我们先删除老旧的答案（在总堆中），更改边权，再向总堆中插入答案。

然后就要向上跳。对于每一条父边，先删除旧答案，再看看我们要改的边在左子树还是在右子树，对于相对dfn大的那一个点的子树进行区间加法（这个子树一定会经过修改边）。最后加入新的答案。

### 实现

存dfn可以按边的深度来存。线段树可以动态开点（懒），也可以按照每一层开线段树。

可删堆可以使用 multiset （懒），也可使用两个 priority_queue （省时间）

每条边记录处理后图中id来经行修改

时间复杂度 $O(n \log^2 n)$ ，空间复杂度 $O(n \log n)$

有不理解可以结合代码

**此写法有点难写，笔者写的有 260 行左右，6.1KB，比其他解法劣不少。**~~可惜没有想到其他写法~~

### Code
```cpp
#include <bits/stdc++.h>
#define FASTIO ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
using namespace std;
using ll = long long;
using pii = pair<int, ll>;
const int N = 2e5 + 5;
const int E = 2e5 + 5;
const int LG = 20;
bool __st__;
struct SGTnode
{
	ll mx, tag;
} seg[N << 6]; // n log n
int LS[N << 6], RS[N << 6], tcnt;
struct SGT // 动态开点线段树，实现区间加法，单点赋值（全局max直接看根）
{
#define ls LS[id]
#define rs RS[id]
#define mid ((tl + tr) >> 1)
	void merge(int id) { seg[id].mx = max(seg[ls].mx, seg[rs].mx); }
	void pushd(int id)
	{
		if (seg[id].tag != 0)
		{
			if (ls)
			{
				seg[ls].tag += seg[id].tag;
				seg[ls].mx += seg[id].tag;
			}
			if (rs)
			{
				seg[rs].tag += seg[id].tag;
				seg[rs].mx += seg[id].tag;
			}
			seg[id].tag = 0;
		}
	}
	void add(int &id, int tl, int tr, int l, int r, ll val)
	{
		if (!id)
			id = ++tcnt;
		if (tl > r || tr < l)
			return;
		else if (l <= tl && tr <= r)
			return seg[id].mx += val, seg[id].tag += val, void(0);
		pushd(id);
		add(ls, tl, mid, l, r, val);
		add(rs, mid + 1, tr, l, r, val);
		merge(id);
	}
	void set(int &id, int tl, int tr, int k, ll val)
	{
		if (!id)
			id = ++tcnt;
		if (tl > k || tr < k)
			return;
		else if (tl == tr)
			return seg[id].mx = val, void(0);
		pushd(id);
		set(ls, tl, mid, k, val);
		set(rs, mid + 1, tr, k, val);
		merge(id);
	}
#undef ls
#undef rs
#undef mid
} T;
int rt[E << 1]; // 每个边开两根
struct enode
{
	int u, v, nxt;
	ll w;
	int id;
} edge[E << 1];
int h[N << 1], ecnt = 1;
void adde(int u, int v, ll w, int id)
{
	edge[++ecnt] = {u, v, h[u], w, id};
	h[u] = ecnt;
}
void addedge(int u, int v, ll w, int id)
{
	adde(u, v, w, id);
	adde(v, u, w, id);
}
int n, q;
ll sb; // w
struct node
{
	int u, v; // 在tmp中 u 表示 id
	ll w;
};
vector<node> tmp[N];
pii iid[N]; // 原图id在三度化完成后的图id
struct Heap
{
	priority_queue<ll> q, del;
	int size() { return q.size() - del.size(); }
	void clean()
	{
		while (del.size() && q.top() == del.top())
			q.pop(), del.pop();
	}
	ll top() { return size() ? (clean(), q.top()) : -1; }
	void insert(ll val) { q.push(val); }
	void erase(ll val) { del.push(val); }
} global;
namespace EdgeDivision //第一次写边分治树，可能有点shi
{
	int cg, all, mn, xL, xR, Lsz, Rsz;
	int ncnt, ans, pa[N << 1], siz[N];
	int L[N << 1], R[N << 1];
	int dcnt, dfn[LG][N << 1], sz[LG][N << 1];
	bitset<N << 1> mark;
	void Find(int u, int fa) // 找重边
	{
		siz[u] = 1;
		for (int i = h[u]; i; i = edge[i].nxt)
		{
			int v = edge[i].v;
			if (mark[i >> 1] || fa == v)
				continue;
			Find(v, u);
			siz[u] += siz[v];
			int cur = max(siz[v], all - siz[v]);
			if (mn > cur)
				mn = cur, cg = i, xL = u, xR = v, Lsz = all - siz[v], Rsz = siz[v];
		}
	}
	void add(int u, int fa, int tp, int dep, ll d) // 将 u 子树内每个点距离加入线段树，同时计算dfn
	{
		if (!dfn[dep][u])
			dfn[dep][u] = ++dfn[dep][0];
		T.set(rt[tp], L[tp], R[tp], dfn[dep][u], d);
		sz[dep][u] = 1;
		for (int i = h[u]; i; i = edge[i].nxt)
		{
			int v = edge[i].v;
			if (v == fa || mark[i >> 1])
				continue;
			add(v, u, tp, dep, d + edge[i].w);
			sz[dep][u] += sz[dep][v];
		}
	}
	// 左最大+重边长+右最大
	ll getAns(int eid) { return seg[rt[eid << 1]].mx + edge[eid << 1].w + seg[rt[eid << 1 | 1]].mx; }
	void dfs(int u, int puid, int dep) // 分治
	{
		cg = -1;
		mn = n * 2 + 1, Find(u, 0);
		if (!~cg)
			return;
		mark[cg >> 1] = 1;
		int ls = Lsz, rs = Rsz;
		int xl = xL, xr = xR;
		int ccg = cg, cid = cg >> 1;
		if (edge[ccg].id)
			iid[edge[ccg].id] = {ccg >> 1, dep};
		pa[cg >> 1] = puid;
		// 对左加，确定dfn距离
		L[cid << 1] = dfn[dep][xl] = ++dfn[dep][0];
		R[cid << 1] = L[cid << 1] + ls - 1;
		add(xl, -1, cid << 1, dep, 0);
		// 对右加，确定dfn距离
		L[cid << 1 | 1] = dfn[dep][xr] = ++dfn[dep][0];
		R[cid << 1 | 1] = L[cid << 1 | 1] + rs - 1;
		add(xr, -1, cid << 1 | 1, dep, 0);
		global.insert(getAns(cid)); // 别忘了加答案
		all = ls;
		dfs(xl, ccg >> 1, dep + 1);
		all = rs;
		dfs(xr, ccg >> 1, dep + 1);
	}
	void dfs_build(int u, int fa) // 三度化，写的不好，别参考
	{
		if ((int)tmp[u].size() - (fa != 0) <= 2)
		{
			for (auto [id, v, w] : tmp[u])
				if (v != fa)
					addedge(u, v, w, id);
		}
		else
		{
			int pre = u;
			for (int i = 0; i < (int)tmp[u].size() - 2; i++)
			{
				if (tmp[u][i].v == fa)
					continue;
				addedge(pre, ++ncnt, 0, 0);
				addedge(pre, tmp[u][i].v, tmp[u][i].w, tmp[u][i].u);
				pre = ncnt;
			}
			if (tmp[u].back().v != fa)
				addedge(pre, tmp[u].back().v, tmp[u].back().w, tmp[u].back().u);
			if ((*prev(prev(tmp[u].end()))).v != fa)
				addedge(pre, (*prev(prev(tmp[u].end()))).v, (*prev(prev(tmp[u].end()))).w, (*prev(prev(tmp[u].end()))).u);
		}
		for (auto [id, v, w] : tmp[u])
			if (v != fa)
				dfs_build(v, u);
	}
	void Build()
	{
		ncnt = n;
		dfs_build(1, 0);
		all = ncnt;
		dfs(1, 0, 0);
		return;
	}
	void Upd(int eid, int dep, ll dt)
	{
		global.erase(getAns(eid));
		global.insert(getAns(eid) + dt);
		edge[eid << 1].w = (edge[eid << 1 | 1].w += dt); // 先改边权
		int u = edge[eid << 1].u, v = edge[eid << 1].v;
		while (pa[eid])
		{
			dep--;
			int fa = pa[eid];
			if (dfn[dep][u] > dfn[dep][v])
				swap(u, v);
			// 删
			global.erase(getAns(fa));
			// 改，根据dfn看左右子树
			if (L[fa << 1] <= dfn[dep][v] && dfn[dep][v] + sz[dep][v] - 1 <= R[fa << 1])
				T.add(rt[fa << 1], L[fa << 1], R[fa << 1], dfn[dep][v], dfn[dep][v] + sz[dep][v] - 1, dt);
			else if ((L[fa << 1 | 1] <= dfn[dep][v] && dfn[dep][v] + sz[dep][v] - 1 <= R[fa << 1 | 1]))
				T.add(rt[fa << 1 | 1], L[fa << 1 | 1], R[fa << 1 | 1], dfn[dep][v], dfn[dep][v] + sz[dep][v] - 1, dt);
			// 加
			global.insert(getAns(fa));
			eid = pa[eid];
		}
	}
}
node ed[N];
bool __ed__;
void PrintMenUse() { cerr << (&__st__ - &__ed__ - 1) / 1048576.0 << '\n'; }
signed main()
{
	FASTIO;
	PrintMenUse();
	cin >> n >> q >> sb;
	for (int i = 1, u, v; i < n; i++)
	{
		ll w;
		cin >> u >> v >> w;
		ed[i] = {u, v, w};
		tmp[u].push_back({i, v, w});
		tmp[v].push_back({i, u, w});
	}
	EdgeDivision::Build();
	ll lst = 0;
	for (int i = 1; i <= q; i++)
	{
		int id;
		ll nw;
		cin >> id >> nw;
		id = 1ll * (id + lst) % (n - 1) + 1;
		nw = (nw + lst) % sb;
		auto [eid, dep] = iid[id];
		EdgeDivision::Upd(eid, dep, nw - ed[id].w);
		ed[id].w = nw;
		cout << (lst = global.top()) << '\n';
	}
	return 0;
}
```
